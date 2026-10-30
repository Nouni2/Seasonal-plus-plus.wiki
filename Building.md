## Requirements

- A C++20 compiler; the executables use C++23 for `std::print`. Developed with
  GCC 15.2 (MSYS2 UCRT64 on Windows).
- CMake ≥ 3.28 and Ninja.
- Optional, for `spp_spiral`: GLFW 3, GLEW, GLM and OpenGL 3.3. The target is
  built automatically when they are found, and skipped otherwise.

## Build

```sh
cmake --preset release
cmake --build --preset release
.\spp day 2026-06-21 48.8566 2.3522
```

| Preset | Output | Purpose |
|---|---|---|
| `release` | `build/release/` | Optimized |
| `debug` | `build/debug/` | Debug information, no optimization |

CMake options:

| Option | Default | Effect |
|---|---|---|
| `SPP_NATIVE` | `OFF` | Adds `-march=native` |
| `SPP_BUILD_APPS` | top level | Builds `spp` and, when GLFW/GLEW/GLM are found, `spp_spiral` |
| `SPP_BUILD_VALIDATION` | top level | Builds the `spp_cache_check` accuracy tool |
| `SPP_BUILD_BENCH` | `OFF` | Builds the `spp_bench` benchmark |
| `SPP_BUILD_FIGURES` | `OFF` | Builds `spp_figures`, which renders the README figures |
| `SPP_INSTALL` | top level | Generates the install rules and the CMake package |
| `SPP_BUILD_CAPI` | `OFF` | Builds `spp_capi`, the [C interface](C-Interface) as a shared library, and `spp_capi_test` |

"Top level" means `ON` when Spp is built on its own and `OFF` when it is
included by another project, which then gets only the library.

## Using Spp from another project

Spp builds as a static library, `libspp.a`, or `libsppd.a` for Debug. Install it
together with its headers and a CMake package:

```sh
cmake --preset release && cmake --build --preset release && cmake --install build/release
cmake --preset debug   && cmake --build --preset debug   && cmake --install build/debug
```

The presets install into `install/` at the repository root (ignored by git).
Both configurations can share this prefix:

```
install/
├── include/spp/...               public headers
├── lib/libspp.a, lib/libsppd.a   Release and Debug archives
├── lib/cmake/Spp/                SppConfig.cmake, version file, targets
└── share/licenses/Spp/LICENSE
```

The consuming project finds the package and links the `spp::spp` target. The
target carries the include path and the C++20 requirement:

```cmake
find_package(Spp 1.0 CONFIG REQUIRED)
target_link_libraries(app PRIVATE spp::spp)
```

Point CMake at the prefix when configuring, for example with
`-DCMAKE_PREFIX_PATH=<path to Seasonal++>/install`. The library has no
dependencies outside the C++ standard library.

Alternatively, add the source tree directly, which builds only the library:

```cmake
add_subdirectory(<path to Seasonal++> spp)
target_link_libraries(app PRIVATE spp::spp)
```

The [floating-point flags](#floating-point-policy) are private to the library's
own sources and are not passed to consumers. There is one exception: the inline
angle helpers `norm360` and `wrap180` in `spp/core/angles.hpp`. If a program
uses them in a file built with `-ffast-math`, the linker keeps only one copy of
each, and that copy may be the fast-math one. Build such files without
fast-math.

The build first compiles `tools/vsop_gen`, which turns `data/VSOP87D.ear` into
`build/<preset>/generated/spp/vsop87d_earth_terms.inc` (see
[VSOP87D tables](Solar-Position#vsop87d-tables)).

On Windows with MSYS2, the executables link against the UCRT64 runtime DLLs,
so `C:\msys64\ucrt64\bin` must be on `PATH` to run them.

## Floating-point policy

All targets are compiled with:

- `-fno-fast-math`: strict IEEE 754 semantics.
- `-ffp-contract=off`: no implicit fused multiply-add, so results do not depend
  on the target CPU.
- `-fexcess-precision=standard`: no hidden extended-precision intermediates.

All computation is in `double`.

> **Note (CLM-02).** These flags control the compiler's own arithmetic. Transcendental functions (`sin`, `cos`, `atan2`, `pow`, `fmod`, …) come from the platform's C math library, which is not correctly rounded and differs between platforms, so last-bit results can differ across platforms. See [Known issues](Known-Issues).
