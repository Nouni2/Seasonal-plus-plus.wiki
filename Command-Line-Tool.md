## What the `spp` executable is and is not

**It is** a thin demonstration front end (`apps/spp/main.cpp`, about 180
lines). It parses arguments, calls a handful of library functions and prints
the results. It contains no astronomy of its own. It exists for quick one-off
queries and for checking results by eye.

**It is not** the engine, and not a complete interface to it. It offers three
fixed outputs (`sun`, `day`, `year`) and exposes only a small part of the API.
For example, it prints sunrise and sunset *times* but not the Sun's azimuth at
those times. It prints no twilight instants, no altitude curves and no events
for custom target altitudes. The library computes all of these.

**Rule:** if the executable doesn't print something, that is a limitation of
the executable, never of Spp. To get anything else, write a C++ program that
links the `spp` library and calls the API directly (see [Library](Library-API)).
Any quantity the API provides can be computed at any instant, combined with
others, and fed to whatever consumes it (files, plots, visualizations).
Extending the executable is optional and never required to use the engine.

## Commands

```
spp sun  YYYY-MM-DD HH:MM[:SS] [LAT LON [ELEV]]   Sun at a UTC instant
spp day  YYYY-MM-DD LAT LON [ELEV]                transit, sunrise, sunset, day length
spp year YYYY LAT LON [ELEV]                      one CSV row per day

options:
  --dut1=S          UT1 - UTC in seconds (default: estimated, see §2.5)
  --pressure=MBAR   surface pressure for refraction (default: 1010 mbar at sea
                    level, scaled to the elevation)
  --temp=C          surface temperature for refraction (default 10)
  --no-refraction   geometric altitudes
```

Latitude is in degrees, positive North. Longitude is in degrees, positive East.
Elevation is in metres. All times are UTC. Negative (astronomical) years are
accepted, e.g. `-0100-03-01`.

## `spp sun`

At the March equinox of 2026, λ passes through 0°:

```
PS> .\spp sun 2026-03-20 14:46 48.8566 2.3522 35
time        2026-03-20T14:46:00Z  (ΔT 69.11 s, DUT1 +0.072 s estimated)
ecliptic    λ 0.00004519°  β 0.00010129°  R 0.995917594 AU
equatorial  α 0.00000117° (0.00000008 h)  δ 0.00011091°
nutation    Δψ 6.2158"  Δε 9.1308"  ε 23.43841879°
sidereal    GMST 39.64810164°  GAST 39.64968578°
horizontal  alt 29.298435° (geometric 29.268563°)  az 230.094007°
```

Without a location, only the geocentric lines are printed.

## `spp day`

Tromsø at the June solstice, above the Arctic Circle:

```
PS> .\spp day 2026-06-21 69.6492 18.9553
type      POLAR_DAY
transit   2026-06-21T10:45:59Z
sunrise   -
sunset    -
duration  24.0000 h
```

Events are reported in UTC. For Sydney, sunrise falls on the previous UTC date:

```
PS> .\spp day 2026-12-21 -33.8688 151.2093 58
type      NORMAL
transit   2026-12-21T01:53:01Z
sunrise   2026-12-20T18:40:18Z
sunset    2026-12-21T09:05:45Z
duration  14.4240 h
```

## `spp year`

```
PS> .\spp year 2026 48.8566 2.3522
date,type,transit_utc,sunrise_utc,sunset_utc,duration_h
2026-01-01,NORMAL,2026-01-01T11:54:09Z,2026-01-01T07:43:33Z,2026-01-01T16:04:56Z,8.356327
2026-01-02,NORMAL,2026-01-02T11:54:37Z,2026-01-02T07:43:30Z,2026-01-02T16:05:56Z,8.374047
...
```

Event times are full ISO timestamps, because they can fall on the UTC date
before or after the row's date. For 1582, the ten days removed by the
Gregorian reform (October 5–14) are skipped.

## Usage text

Run with no arguments (or wrong ones), `spp` prints its usage and exits with code 2:

```text
usage:
  spp sun  YYYY-MM-DD HH:MM[:SS] [LAT LON [ELEV]]
  spp day  YYYY-MM-DD LAT LON [ELEV]
  spp year YYYY LAT LON [ELEV]
options: --dut1=S --pressure=MBAR --temp=C --no-refraction
  DUT1 is estimated and pressure follows the elevation unless given
```

Options can go anywhere on the command line.

## Options in practice

**`--dut1`** supplies UT1 − UTC instead of the estimate. The `time` line no longer says `estimated`,
and the hour-angle-dependent values move slightly:

```text
PS> .\spp sun 2026-06-21 10:00 48.8566 2.3522 35 --dut1=0.05
time        2026-06-21T10:00:00Z  (ΔT 69.13 s, DUT1 +0.050 s)
ecliptic    λ 90.06330754°  β -0.00005592°  R 1.016197826 AU
equatorial  α 90.06900068° (6.00460005 h)  δ 23.43791850°
nutation    Δψ 7.7966"  Δε 7.7046"  ε 23.43798959°
sidereal    GMST 59.61745446°  GAST 59.61944150°
horizontal  alt 56.320118° (geometric 56.308870°)  az 128.830139°
```

**`--no-refraction`** makes every altitude geometric. For `day`, sunrise and sunset become the instants
the geometric center is one semidiameter below the horizon, about 5 minutes later and earlier than
with refraction:

```text
PS> .\spp day 2026-06-21 48.8566 2.3522 35 --no-refraction
type      NORMAL
transit   2026-06-21T11:52:24Z
sunrise   2026-06-21T03:51:21Z
sunset    2026-06-21T19:53:27Z
duration  16.0351 h
```

**`--pressure`** and **`--temp`** set the atmosphere for refraction (default: 1010 mbar scaled to the
elevation, and 10 °C).

## Beyond the command line

The executable prints three fixed outputs. Twilight, custom altitudes, altitude curves, azimuths at
sunrise, many observers and everything else are one short program away: see the
[Cookbook](Cookbook).
