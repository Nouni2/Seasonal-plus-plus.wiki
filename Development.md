For working on Spp itself: building every target, running the checks, keeping the data tables current,
and making a release.

## Toolchain

- GCC 15 (MSYS2 UCRT64 on Windows), CMake ≥ 3.28, Ninja. Clang and MSVC flags exist but are untested.
- Optional, for `spp_spiral`: GLFW 3, GLEW, GLM, OpenGL 3.3.

## Presets and targets

```powershell
cmake --preset release; cmake --build --preset release
cmake --preset debug;   cmake --build --preset debug
```

| Target | Built when | What it is |
|---|---|---|
| `spp` (library) | Always | `libspp.a` / `libsppd.a` |
| `vsop_gen` | Always | Generates the VSOP87D tables at build time |
| `spp_cli` (output `spp`) | `SPP_BUILD_APPS` (on at top level) | The command-line front end |
| `spp_spiral` | `SPP_BUILD_APPS` and GLFW/GLEW/GLM found | Sunrise/sunset azimuth spirals viewer |
| `spp_cache_check` | `SPP_BUILD_VALIDATION` (on at top level) | Ephemeris cache accuracy check |
| `spp_bench` | `-DSPP_BUILD_BENCH=ON` | Benchmark |
| `spp_figures` | `-DSPP_BUILD_FIGURES=ON` | Renders the README figures |

All options: [Building](Building#build).

## Checks to run before committing

From `build\release`:

```powershell
.\spp_cache_check          # Ephemeris cache precision check; must print PASS
.\spp_pipeline_check       # End-to-end 80-bit precision gate; must print PASS
.\spp day 2026-06-21 48.8566 2.3522 35
```

The `spp day` output must match the example in the README exactly:

```text
type      NORMAL
transit   2026-06-21T11:52:24Z
sunrise   2026-06-21T03:46:32Z
sunset    2026-06-21T19:58:17Z
duration  16.1959 h
```

A change that is meant to alter results (for example, numerical refactoring) changes this output; update the
README and the wiki examples in the same change. For performance work, also run `spp_bench`
([Validation tools](Validation-Tools)).

## Floating-point rules

- Never add fast-math or any of its sub-flags, and never allow floating-point contraction (FMA). The
  flags are set per compiler in `cmake/SppFlags.cmake`.
- Every change that alters rounding must be verified against an extended-precision reference:
  - **[B] changes** (refactorings, memory layouts, branch optimizations): must remain bit-identical across platforms.
  - **[R] changes** (algorithmic changes, reassociations): must pass the precision gate in `tools/pipeline_check.cpp` without regressing maximum or RMS error.
- The cache must keep passing `spp_cache_check`.

## Keeping the data tables current

Two tables go stale and must be updated by hand.

### Leap seconds

`src/core/time.cpp`:

- `kLeapSeconds`: one `{MJD, TAI − UTC}` entry per leap second.
- `kLeapSecondsValidUntilMjd`: the date up to which the table is known.

Source: the IERS `Leap_Second.dat` file, updated after each IERS Bulletin C (January and July). The
file states the expiry date to use. Current value: MJD 61584 = 2027-06-28 (Bulletin C 72). Update the
same date in the README (§2.5, the error budget, Limitations) and in the [Time and ΔT](Time-and-Delta-T) page.

### Observed ΔT

`src/model/delta_t_observed.hpp`:

- Monthly lookup table generated from IERS EOP 20 C04 daily series (`eopc04.1962-now`) and IERS `Leap_Second.dat`.
- Regenerate using `python tools/delta_t_table.py` when a new IERS C04 dataset is released.
- The table automatically updates the valid range and interpolation endpoints. Reflect the new boundary date in [Time and ΔT](Time-and-Delta-T).

## Making a release

The procedure used for 1.0.0:

1. **Version.** Set `project(Spp VERSION x.y.z)` in `CMakeLists.txt`, the version badge and the
   changelog in the README. Commit and push.
2. **Tag** the release commit and push the tag:
   ```powershell
   git tag -a vX.Y.Z -m "Spp X.Y.Z"
   git push origin vX.Y.Z
   ```
3. **Build and install** both configurations:
   ```powershell
   cmake --preset release; cmake --build --preset release; cmake --install build/release
   cmake --preset debug;   cmake --build --preset debug;   cmake --install build/debug
   ```
4. **Package:** the `install\` tree plus `bin\` with `spp.exe` and the runtime DLLs it needs
   (`libstdc++-6.dll`, `libgcc_s_seh-1.dll`, `libwinpthread-1.dll` from the UCRT64 `bin` folder), zipped as
   `spp-X.Y.Z-windows-x86_64.zip`.
5. **Publish:** Releases → New release → select the tag, title `Seasonal++ X.Y.Z`, paste the release
   notes (highlights, usage, downloads, known issues), attach the zip, publish.
6. **Wiki:** update [Known issues](Known-Issues), [Changelog](Changelog) and the version in the footer.

## Tracking work

Work is tracked in the repository's issues:

- **Milestones** are the [Roadmap](Roadmap) phases: `1.0.1 Correctness`, `1.1 Free speed`,
  `1.2 Sub-0.1 µs (optional)`, `1.3 Events and batch`.
- **Labels:** a severity (`S1-critical` … `S4-note`) and a kind (`kind/bug`, `kind/claim`, `kind/perf`,
  `kind/test`, `kind/build`, `kind/api`).
- Each audit finding has one issue, titled with its ID (`BUG-09: …`, `PERF-08: …`), with the full detail
  and its acceptance criterion. Reference the issue in the commit that fixes it, for example
  `Fix sunrise/sunset upper-limb condition (#1)`.
