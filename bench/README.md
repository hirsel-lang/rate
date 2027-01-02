# Benchmark

Nanoseconds per GCRA and token-bucket decision with one limiter per key, for 1 to
1,000,000 keys in a map. The `map` rows cost the lookup alone. The program fails if
either limiter admits a different total from a separate count.

This benchmark is a workspace member of the repository. From the repository root:

```sh
hirsel build bench --release --frozen -o run && ./run
```

On one core of an Intel Core i9-13900, the range of three runs in nanoseconds per
decision, lookup included:

| Keys | Lookup alone | GCRA | Token bucket |
|---:|---:|---:|---:|
| 1 | 5–8 | 21–28 | 11–13 |
| 1,000 | 5–6 | 24–25 | 12–15 |
| 100,000 | 37–97 | 97–159 | 61–168 |
| 1,000,000 | 98–115 | 190–211 | 163–189 |
