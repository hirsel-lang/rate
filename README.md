# Hirsel rate

`hirsel.ai/rate@1` provides five deterministic modules. Each instance has
constant-size state and needs no grants. The only dependency is toolchain
`std@1`. The caller owns the state, supplies monotonic `u64` nanosecond
timestamps and handles scheduling, waiting and I/O.

With the package bound as `rate`, this admits three requests immediately,
then one every 250 milliseconds.

```hirsel
pub fn example() -> bool {
    let Some(take limiter) = rate.gcra.new(250000000, 3) else {
        return false
    }
    let mut g = take limiter
    rate.gcra.check_n(mut g, 0, 3) == Allowed(remaining: 0, reset_after_ns: 750000000)
        && rate.gcra.check(mut g, 1) == Limited(retry_after_ns: 249999999, reset_after_ns: 749999999)
        && rate.gcra.check(mut g, 250000000) == Allowed(remaining: 0, reset_after_ns: 750000000)
}
```

All configuration values are positive. Constructors return `None` on
invalid input. Costs are whole units and zero costs consume nothing.
Use a separate instance for each independent quota or upstream.

## GCRA

`gcra.new(emission_interval_ns, burst)` starts with a full burst.
`check(mut g, now_ns)` spends one unit and `check_n(mut g, now_ns, cost)`
admits the entire batch or spends nothing. `peek(g, now_ns)` previews
exactly what a single check would return without changing the state.

- `Allowed(remaining, reset_after_ns)` reports the number of immediately
  available units after admission and time until full capacity.
- `Limited(retry_after_ns, reset_after_ns)` reports the minimum wait for
  that batch and time until full capacity if no more work is admitted.

The theoretical arrival time stays exact even beyond the timestamp range.
Reported delays saturate at `int.U64_MAX`. A cost above burst is permanently
limited and always reports that value for retry. Check the cost before
scheduling a retry. For HTTP Retry-After, round finite delays up to whole
seconds. Timestamps earlier than the last check use the last check time.

## Token bucket

`bucket.new(capacity, refill_per_sec)` starts full. Use
`available(mut b, now_ns)` for the whole balance and
`try_take(mut b, now_ns, cost)` for immediate admission.
`reserve(mut b, now_ns, cost)` commits the cost and returns `Some(wait_ns)`.
Wait once, then run the reserved work without a second debit. Reservations
are FIFO and cannot be cancelled. A batch above capacity or a ready time
beyond `u64` returns `None` without charging.

Refill keeps billionths of a token. Rounding a reservation up to a whole
nanosecond preserves the surplus for the next request. Before the latest
accounted timestamp, including a future reservation, immediate balance is
zero and new reservations queue behind it.

## Windows

Use `window.fixed(limit, duration_ns)` for fixed windows aligned to zero or
`window.new(limit, duration_ns)` for the two-counter sliding approximation.
The latter assumes the previous window's traffic was uniform and weights
it by the fraction still overlapping. It rounds available quota down.
`allow(mut w, now_ns, cost)` returns `Allowed(remaining)` or
`Limited(remaining)`. Use `remaining(mut w, now_ns)` to advance time
without spending. Older timestamps stay in the latest observed window.

## Circuit breaker

`breaker.new(failure_threshold, success_threshold, open_duration_ns,
half_open_max_probes)` starts closed. Call `allow(mut b, now_ns)` before
work. Pair every true result with one `record_success(mut b, now_ns)` or
`record_failure(mut b, now_ns)`. Use `state(mut b, now_ns)` to advance
and inspect the circuit. Backward timestamps clamp to the latest observation.

Consecutive failures open the circuit. At the timeout it becomes half-open
and admits at most the configured number of simultaneous probes. A failed
probe reopens it immediately. Successful probes free slots until enough
consecutive successes close the circuit.

For overlapping work that may finish after a transition, use
`acquire(mut b, now_ns)` in place of `allow`. On `Some(take permit)`,
call `complete(mut b, now_ns, take permit, success)` once on the same
breaker. Outcomes from earlier phases are ignored.

## Adaptive concurrency

`aimd.new(min_limit, max_limit, rtt_tolerance_ns, (numerator, denominator))`
starts at the minimum. The minimum cannot exceed the maximum. The ratio
is the fraction retained on backoff, strictly between zero and one.
Use `limit(a)` to read the cap and `allow(a, now_ns, in_flight)` before
dispatch. The caller tracks in-flight work.

`on_sample(mut a, now_ns, rtt_ns, did_drop)` returns the new cap. A drop
or RTT above tolerance multiplies the cap by the ratio, rounding down.
Otherwise it grows by one. Both operations respect the configured bounds.
Use `on_load(mut a, now_ns, rtt_ns, did_drop, in_flight)` to suppress
growth below half utilization. Samples older than the last applied sample
are ignored and admission at those times fails closed.

## Checks

The [models](models.hirsel) run random operations against GCRA, the token bucket
and both windows, next to an exact level, arrival time or cost log. Clocks start
at zero and close to `int.U64_MAX`, step backward and sit idle for long periods.
The [benchmark](bench/README.md) measures a decision with up to a million keys.
