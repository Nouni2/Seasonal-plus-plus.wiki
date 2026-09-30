| Target | What it checks |
|---|---|
| `spp_cache_check` | The Chebyshev cache and direct double evaluation, both against the same series evaluated in 80-bit extended precision, at random instants over 1000 BC–3000 AD, densely inside segments, and on both sides of segment boundaries. The cache passes when its worst error is at most twice that of direct evaluation (rounding noise); the program prints PASS or FAIL and exits with 0 or 1. It refuses to compile where `long double` is no wider than `double` |
| `spp_bench` | Throughput of `sun::apparent`, `events::altitude_deg` and `events::day` over a year × latitude grid |
| `spp_figures` | Renders the figures in `docs/images/` as SVG from the library's results: daylight and twilight, day length by latitude, analemma, sun paths, azimuth spirals |

```sh
.\spp_cache_check
cmake --preset release -DSPP_BUILD_BENCH=ON && cmake --build --preset release && .\spp_bench
cmake --preset release -DSPP_BUILD_FIGURES=ON && cmake --build --preset release && .\spp_figures docs/images
```
