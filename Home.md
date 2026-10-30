![Spp](https://raw.githubusercontent.com/wiki/Nouni2/Seasonal-plus-plus/images/banner.svg?v=2)

**Where the Sun is, and when it rises, transits and sets: anywhere, from 1000 BC to 3000 AD.**
Full VSOP87D ephemeris · strict IEEE 754 fp64 · ~0.5 µs per sky position (warm cache) · events solved to 1 µs

Spp is a C++20 library for solar positional astronomy: apparent geocentric coordinates, topocentric refracted altitude and azimuth, sidereal time, nutation, ΔT, and solar event instants from 1000 BC to 3000 AD.

The library is the engine. All computation is exposed through include/spp/. The spp CLI front-end prints a subset of these results. See [What the spp executable is and is not](Command-Line-Tool#what-the-spp-executable-is-and-is-not).

Built for batch evaluation across dates and observer grids. Calculations are verified against an 80-bit extended-precision reference to within double-precision rounding.

```
PS> .\spp day 2026-06-21 48.8566 2.3522 35
type      NORMAL
transit   2026-06-21T11:52:24Z
sunrise   2026-06-21T03:46:32Z
sunset    2026-06-21T19:58:17Z
duration  16.1959 h
```

## Features

- **Solar ephemeris.** The full VSOP87D Earth series (2,425 terms) is compiled
  into the binary as exact hex-float literals, so there are no data files at
  runtime.
- **Apparent place.** Nutation, annual aberration and true obliquity, giving
  right ascension and declination referred to the true equator and equinox of
  date.
- **Earth rotation.** GMST, GAST and local apparent sidereal time, with optional
  DUT1.
- **Time scales.** UTC, UT1 and TT are distinct C++ types, so mixing them is a
  compile error. ΔT comes from observed values and long-term fits. Dates are
  stored as a split Julian Date for full precision over millennia.
- **Observer corrections.** Topocentric parallax on the WGS84 ellipsoid with
  elevation, and atmospheric refraction scaled for pressure and temperature.
- **Events.** Meridian transit, sunrise and sunset (upper limb), civil, nautical
  and astronomical twilight, or any target altitude. Days are classified as
  normal, polar day or polar night.
- **Speed.** About 0.4 µs for a refracted topocentric altitude and about 7 µs for
  a complete sunrise/transit/sunset day, on one core, with a warm cache
  (see [Performance](Performance)).
- **Portable standard C++.** The library has no dependencies beyond the
  standard library. Only the optional `spp_spiral` viewer uses OpenGL.

## Where to go

| If you want to… | Read |
|---|---|
| Write your first program in five minutes | [Getting started](Getting-Started) |
| Copy a working example for a common task | [Cookbook](Cookbook) |
| Look up a function | API reference: [Time and types](API-Time-and-Types) · [Sun](API-Sun) · [Earth](API-Earth) · [Sky](API-Sky) · [Events](API-Events) · [Models](API-Models) |
| Get a quick answer | [FAQ](FAQ), [Glossary](Glossary) |
| Build Spp or use it from another CMake project | [Building](Building) |
| Run quick queries from PowerShell | [Command-line tool](Command-Line-Tool) |
| Understand the units, signs and time scales | [Conventions](Conventions), [Library API overview](Library-API) |
| See how the engine is built, or work on it | [Architecture](Architecture), [Development](Development) |
| Understand every formula the engine uses | [Theory](Theory) and its pages |
| Know how accurate and how fast it is | [Accuracy](Accuracy), [Performance](Performance) |
| See what is wrong today and what comes next | [Known issues](Known-Issues), [Roadmap](Roadmap) |

## Status

This wiki documents **Seasonal++ 1.0.1**. All 1.0.0 correctness defects (BUG-01 through BUG-09) are resolved:
apparent upper-limb refraction for sunrise/sunset, monthly IERS EOP 20 C04 ΔT tables, hardened polar classification,
and strict input validation. Work and future phases are tracked in the repository's
[milestones](https://github.com/Nouni2/Seasonal-plus-plus/milestones) and [issues](https://github.com/Nouni2/Seasonal-plus-plus/issues).

## License

GNU General Public License v3.0 or later. See [LICENSE](https://github.com/Nouni2/Seasonal-plus-plus/src/branch/main/LICENSE).
