## Verification targets

| Target / Tool | Type | Purpose |
|---|---|---|
| `spp_cache_check` | C++ binary | Verifies ephemeris Chebyshev cache and direct fp64 evaluation against 80-bit extended-precision reference over 1000 BC–3000 AD. Exits with 0 on PASS, 1 on failure. |
| `spp_pipeline_check` | C++ binary | End-to-end precision gate for `[R]` changes. Verifies full pipeline (RA, Dec, altitude, azimuth, event solvers) against extended precision. |
| `spp_day_scan` | C++ binary | Scans 88,330 days across latitudes from −90° to +90° to verify polar transitions, ordering, and event classification without failure. |
| `spp_bench` | C++ binary | Benchmark measuring throughput of `sun::apparent`, `events::altitude_deg`, and `events::day` across a year × latitude grid. |
| `spp_figures` | C++ binary | Generates SVG diagrams in `docs/images/` from library outputs. |
| `tools/reference_check.py` | Python script | Runs 40 external cross-validation tests against IAU SOFA/ERFA and Skyfield (JPL DE421). |
| `tools/delta_t_table.py` | Python script | Downloads and parses IERS EOP 20 C04 and Bulletin C leap seconds to regenerate `src/model/delta_t_observed.hpp`. |

---

## Running verification tools

From the release build folder (`build/release`):

```powershell
# Core numerical gates
.\spp_cache_check
.\spp_pipeline_check
.\spp_day_scan

# Benchmarks (built with -DSPP_BUILD_BENCH=ON)
.\spp_bench

# Figure generation (built with -DSPP_BUILD_FIGURES=ON)
.\spp_figures docs/images

# External reference checks (requires python, pyerfa, skyfield)
python tools/reference_check.py
```

---

## `spp_cache_check`

Evaluates 20,202 instants spanning 1000 BC to 3000 AD:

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

- **direct (double)**: Peak error of evaluating series in standard fp64 against 80-bit float.
- **cached**: Peak error of the Chebyshev interpolator against 80-bit float.
- **cache worse at**: Percentage of points where cache error exceeds direct evaluation error (~50% indicates unbiased rounding noise).
- The test passes when every cached quantity is within 2× of the direct evaluation floor.

---

## `spp_bench`

Measured on AMD Ryzen 7 7840HS, GCC 15.2, Release preset:

```text
sun::apparent                0.17 us/call  (20000 calls)
events::altitude_deg         0.43 us/call  (20000 calls)
events::day                  7.39 us/day   (6935 days, 0.051 s total)
```

Evaluated with a warm ephemeris cache after an untimed warm-up pass. See [Performance](Performance) for cold-cache costs.
