# Benchmark

Nanoseconds per GCRA and token-bucket decision with one limiter per key, for 1 to
1,000,000 keys in a map. The `map` rows cost the lookup alone. The program fails if
either limiter admits a different total from a separate count.

The dependency path expects this directory and the library as sibling members of
one workspace. From a new directory `WS` beside this checkout:

```sh
mkdir WS && cp -r CHECKOUT WS/rate && mv WS/rate/bench WS/bench
echo 'pkg_v1.Workspace(members: ["rate", "bench"])' > WS/hirsel.hdata
cd WS/bench && hirsel build . --release --grant Clock --grant Stdout -o ../run && ../run
```

On one core of an Intel Core i9-13900, the range of three runs in nanoseconds per
decision, lookup included:

| Keys | Lookup alone | GCRA | Token bucket |
|---:|---:|---:|---:|
| 1 | 5–8 | 21–28 | 11–13 |
| 1,000 | 5–6 | 24–25 | 12–15 |
| 100,000 | 37–97 | 97–159 | 61–168 |
| 1,000,000 | 98–115 | 190–211 | 163–189 |
