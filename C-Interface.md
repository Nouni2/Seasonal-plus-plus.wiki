`include/spp/spp_c.h` is a C interface to the engine, for programs in other
languages (C, C#, Python, …). It is built, with `-DSPP_BUILD_CAPI=ON`, as a
shared library that contains the whole engine and exports only the functions
of the header: `spp.dll` on Windows, `spp_capi.so` on Linux and
`spp_capi.dylib` on macOS. It is a thin
front end: `capi/spp_c.cpp` converts types, validates input and calls the C++
API, and computes no astronomy of its own.

## Contract

- No C++ type crosses the interface and no exception escapes it. Every
  function returns an `int32_t` status: `SPP_OK`, `SPP_E_ARGUMENT` (null
  pointer, wrong `struct_size`, a date that does not exist, a non-finite or
  out-of-range value), `SPP_E_RANGE` (outside the years −1000 to 3000) or
  `SPP_E_INTERNAL`.
- Instants are UTC Unix milliseconds (`int64_t`, days of 86,400 s as in Spp's
  UTC), rounded to the nearest millisecond. Every name that holds one ends
  in `utc_ms`.
- Fixed physical assumptions: the observer on the WGS84 ellipsoid at the given
  elevation, the standard atmosphere
  ([§12](Observer-Corrections#12-atmospheric-refraction)), DUT1 estimated
  ([§2.5](Time-and-Delta-T#25-time-scales)).
- Layout: `spp_observer` is three `double`s (24 bytes); `spp_solar_day` is six
  `int32_t`, five `int64_t` and a `double` (72 bytes), with no padding. The
  caller sets `struct_size`; `spp_c_solar_day_size()` and
  `spp_c_abi_version()` (`SPP_C_ABI_VERSION`, now 1) let a caller check the
  library it loaded. `spp_c_library_version()` returns the Spp version and
  source revision, `<version>+<commit>`, with `-dirty` when the build had
  uncommitted changes.
- Thread-safe, like the library.

| Function | Result |
|---|---|
| `spp_solar_day_utc(obs, y, m, d, &day)` | `events::day` for a UTC date, plus civil dawn and dusk (`events::crossing` at −6°): day type, transit, and sunrise, sunset, dawn and dusk each with a presence flag; the duration within the 24 h window ([§13.2](Events#132-one-day)) |
| `spp_upper_limb_altitude(obs, utc_ms, &alt)` | `events::upper_limb_altitude_deg`: positive when the Sun is up, by the same definition as sunrise and sunset |
| `spp_upper_limb_altitudes(obs, start_utc_ms, step_ms, count, alt[])` | The same at `count` evenly spaced instants (an hourly series in one call) |

A day of type `SPP_DAY_NORMAL` can lack sunrise or sunset (next to polar day,
and within about 0.1° of a pole, [§13.2](Events#132-one-day)), so callers read
the presence flags, never a zero time. The day is Spp's 24 h window centered on
transit, found from 12:00 − longitude/15 h UTC on the given UTC date: a program
that works with local calendar dates picks, among the neighbouring UTC dates,
the one whose transit falls on its local date.

## Building on Windows

In the MSYS2 UCRT64 shell, the toolchain of the presets:

```sh
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake \
                   mingw-w64-ucrt-x86_64-ninja
cmake --preset capi
cmake --build --preset capi
./build/capi/spp_capi_test.exe          # prints PASS
objdump -p build/capi/spp.dll | grep "DLL Name"   # only Windows system DLLs
```

With MinGW the DLL links libgcc, libstdc++ and winpthread statically, so it
depends only on Windows system DLLs (`KERNEL32.dll` and the Universal C
Runtime, `api-ms-win-crt-*.dll`, part of Windows 10 and later). `objdump -p`
must list nothing from the MSYS2 folders (`libstdc++-6.dll`,
`libgcc_s_seh-1.dll`, `libwinpthread-1.dll`). With MSVC, the C runtime is linked
statically instead. To ship it, take `spp.dll`, `include/spp/spp_c.h` and
`LICENSE`, and record `spp_c_library_version()`: a `-dirty` suffix means the
build had uncommitted changes. On Linux and macOS, `-DSPP_BUILD_CAPI=ON` builds
the shared library and the same test.

## Test

`spp_capi_test` is written in C, so it also checks that the header is valid C.
It checks the layout and versions, the error codes for invalid input, 14 reference days
(`capi/spp_capi_test_cases.inc`: Paris, Reykjavík, Tromsø at both solstices, a
day next to polar day, Sydney, Kiritimati (UTC+14), Apia (UTC+13), Quito, both
poles near an equinox, 500 BC and 2999 AD) to 1 ms, the definitions at every
sunrise and sunset (upper limb at 0 within 10⁻⁵°, rising or setting), the order
of the events, and the batch function against single calls. The reference days
were computed on Linux x86-64 with GCC 14.2 and agree exactly with the C++ API;
the 1 ms tolerance allows for another platform's math library moving a result
across a millisecond boundary.
