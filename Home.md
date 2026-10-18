![Spp](https://raw.githubusercontent.com/wiki/Nouni2/Seasonal-plus-plus/images/banner.svg)

**Where the Sun is, and when it rises, transits and sets: anywhere, from 1000 BC to 3000 AD.**
Full VSOP87D ephemeris · strict IEEE 754 fp64 · ~0.4 µs per sky position (warm cache) · events solved to 1 µs

Spp is a C++20 library for high-precision solar positional astronomy. It
computes where the Sun is and when it rises, transits and sets: apparent
geocentric coordinates, topocentric refracted altitude and azimuth, sidereal
time, nutation, ΔT, and event instants for any place and date from 1000 BC to
3000 AD.

**The library is the engine.** Everything Spp can compute is available through
its C++ API (`include/spp/`). The `spp` executable is a small demonstration
front end that prints a few fixed results. It is not the engine, and what it
does not print says nothing about what the engine can compute. See
[What the `spp` executable is and is not](Command-Line-Tool#what-the-spp-executable-is-and-is-not).

It is built for large batch workloads, such as every day of a year across a
grid of latitudes. It never trades accuracy for speed: every shortcut is
measured against an extended-precision evaluation of the same theory and must
match it to within double-precision rounding.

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
| See what is wrong today and what comes next | [Known issues](Known-Issues), [Roadmap](Roadmap), [Audit](Audit) |

## Status

This wiki documents **Spp 1.0.0** (commit `76ba0bc`). Open defects found by the 2026-09-30 audit are
listed in [Known issues](Known-Issues); the most important is BUG-09, a systematic bias in sunrise
and sunset times. Work is tracked in the repository's
[milestones](http://gitea.nas/nouni/Seasonal-plus-plus/milestones) and [issues](http://gitea.nas/nouni/Seasonal-plus-plus/issues).

## License

GNU General Public License v3.0 or later. See [LICENSE](http://gitea.nas/nouni/Seasonal-plus-plus/src/branch/main/LICENSE).
