The theories behind the engine, exposed directly. Namespace `spp::model::<theory>`, headers under
`spp/model/`. **These headers are not included by `spp/spp.hpp`**; include the ones you need.

Most programs never call these: `sun`, `earth`, `sky` and `events` use them for you, with caching.
Call them to use a theory on its own, to compare against a reference, or to study it.

| Namespace | Header | Theory |
|---|---|---|
| [`vsop87d`](#vsop87d) | `spp/model/vsop87d.hpp` | VSOP87D heliocentric Earth |
| [`iau1980`](#iau1980) | `spp/model/iau1980.hpp` | IAU 1980 nutation |
| [`laskar`](#laskar) | `spp/model/laskar.hpp` | Mean obliquity |
| [`meeus`](#meeus) | `spp/model/meeus.hpp` | Calendar ↔ Julian Date, GMST |
| [`espenak_meeus`](#espenak_meeus) | `spp/model/espenak_meeus.hpp` | ΔT |
| [`saemundsson`](#saemundsson) | `spp/model/saemundsson.hpp` | Atmospheric refraction |

## vsop87d

```cpp
struct Term { double a, b, c; };                        // a * cos(b + c * t)
struct Spherical { double l_rad, b_rad, r_au; };        // l_rad not normalized
Spherical earth(double t);                              // t: Julian millennia of TT from J2000.0
```

The complete VSOP87D series for the Earth (2,425 terms): heliocentric longitude, latitude and radius
vector referred to the dynamical ecliptic and equinox of date.

**This is the direct series, not the cache:** each call evaluates all 2,425 terms (tens of
microseconds). `sun::geometric` serves the same values from the ephemeris cache in well under a
microsecond.

## iau1980

```cpp
struct Nutation { double dpsi_arcsec, deps_arcsec; };
Nutation nutation(double T);   // T: Julian centuries of TT from J2000.0
```

The full IAU 1980 nutation series, 106 terms, in arcseconds. Direct evaluation; `earth::nutation`
serves it from the cache.

## laskar

```cpp
double mean_obliquity_deg(double T);   // T: Julian centuries of TT from J2000.0
```

Laskar (1986) mean obliquity, degrees; valid for |T| < 100 centuries.

## meeus

```cpp
struct SplitJd { std::int64_t day; double frac; };       // frac not normalized; 0.0 is noon
struct CalendarDay { int year, month, day; double day_fraction; };   // from civil midnight, [0, 1)

SplitJd jd_from_civil(const CivilDateTime& c);
CalendarDay calendar_from_jd(std::int64_t day, double frac);
double gmst_deg(std::int64_t whole_days_since_j2000_ut1, double frac);
```

Meeus, *Astronomical Algorithms*, chapter 7 (calendar dates ↔ Julian Dates, with the Julian/Gregorian
switch at 1582-10-15) and formula 12.4 (GMST, in split precision). `Time` uses these internally.

## espenak_meeus

```cpp
double delta_t_seconds(double decimal_year);
```

ΔT = TT − UT1 in seconds: observed annual values 2005–2026 (interpolated), a bridge to 2050, and the
Espenak–Meeus polynomials elsewhere. Pass `Time::decimal_year()`.

```cpp
spp::model::espenak_meeus::delta_t_seconds(1900.0);   // -2.79
spp::model::espenak_meeus::delta_t_seconds(2000.0);   // 63.86
spp::model::espenak_meeus::delta_t_seconds(2100.0);   // 202.7 (a prediction)
```

Observed values (1972–2026) are interpolated monthly from IERS EOP 20 C04. Details and the full model:
[Time and ΔT §2.6](Time-and-Delta-T#26-δt).

## saemundsson

```cpp
double apparent_altitude_deg(double geometric_alt_deg, double pressure_mbar, double temp_c);
```

Saemundsson (1986) refraction (Meeus 16.4), scaled by (P/1010)·(283/(273 + T)), applied down to −2°
and faded linearly to zero at −4°. Returns the apparent altitude. `sky::refraction` calls it.
