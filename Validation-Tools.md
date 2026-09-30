| Target | What it checks |
|---|---|
| `spp_cache_check` | The Chebyshev cache and direct double evaluation, both against the same series evaluated in 80-bit extended precision, at random instants over 1000 BC–3000 AD, densely inside segments, and on both sides of segment boundaries. The cache passes when its worst error is at most twice that of direct evaluation (rounding noise); the program prints PASS or FAIL and exits with 0 or 1. It refuses to compile where `long double` is no wider than `double` |
| `spp_bench` | Throughput of `sun::apparent`, `events::altitude_deg` and `events::day` over a year × latitude grid |
| `spp_figures` | Renders the figures in `docs/images/` as SVG from the library's results: daylight and twilight, day length by latitude, analemma, sun paths, azimuth spirals |

From the build folder (`build
elease`):

```powershell
.\spp_cache_check
cmake --preset release -DSPP_BUILD_BENCH=ON && cmake --build --preset release && .\spp_bench
cmake --preset release -DSPP_BUILD_FIGURES=ON && cmake --build --preset release && .\spp_figures docs/images
```

## `spp_cache_check` output

A passing run (release build, about 8 s):

```text
20202 instants, 1000 BC .. 3000 AD; error vs extended-precision evaluation
         direct (double)            cached  cache worse at
L         1.195e-05 "       1.175e-05 "         47.5 %
B         3.339e-11 "       3.264e-11 "         51.0 %
R         1.090e-13 AU      9.012e-14 AU        49.3 %
dpsi      1.792e-10 "       2.011e-10 "         56.8 %
deps      8.375e-11 "       8.196e-11 "         50.8 %
PASS
```

How to read it:

- **direct (double)**: the worst error of evaluating the series directly in double precision, against
  the same series in 80-bit extended precision. This is the floor that double precision allows.
- **cached**: the worst error of the Chebyshev cache against the same reference.
- **cache worse at**: the share of instants where the cache is further from the reference than direct
  evaluation. About 50% means the two are equally good and which one is closer is random.
- The check passes when every `cached` value is at most twice its `direct` value. It exits with 1 on
  failure, so it can gate a build.

## `spp_bench` output

Three runs on an AMD Ryzen 7 7840HS, GCC 15.2, release preset:

```text
sun::apparent                0.17 us/call  (20000 calls)
events::altitude_deg         0.43 us/call  (20000 calls)
events::day                  7.39 us/day   (6935 days, 0.051 s total)
```

The benchmark times each loop once after an untimed warm-up run, so every figure is with a warm
ephemeris cache. Expect a few percent of variation between runs. See [Performance](Performance) for the
cold-cache cost and a per-stage breakdown.
