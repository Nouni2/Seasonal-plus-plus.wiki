> This page is the overview. Every function is documented in detail in the API reference: [Time and types](API-Time-and-Types), [Sun](API-Sun), [Earth](API-Earth), [Sky](API-Sky), [Events](API-Events), [Models](API-Models). New to Spp? Start with [Getting started](Getting-Started).

Link against the `spp` target and include `spp/spp.hpp`, or individual headers.
The library is C++20; this example prints with `std::println`, which needs
C++23.

```cpp
#include <print>
#include "spp/spp.hpp"

int main() {
    // An instant in UTC, and an observer (longitude positive East).
    const auto t = spp::Time::from_utc(2026, 3, 20, 14, 46, 0.0);
    const spp::Observer paris{48.8566, 2.3522, 35.0};

    // Apparent geocentric position of the Sun (uses Terrestrial Time).
    const spp::Equatorial eq = spp::sun::apparent(t.tt());
    std::println("RA {:.6f} h  Dec {:+.6f} deg", eq.ra_hours(), eq.dec_deg);

    // The Sun in the observer's sky: refracted altitude and azimuth.
    const spp::Horizontal sky = spp::sun::horizontal(t, paris);
    std::println("altitude {:+.6f} deg  azimuth {:.6f} deg", sky.alt_deg, sky.az_deg);

    // Sunrise, sunset and day length. Next to polar day or night either can be
    // missing, so check before use.
    const auto day = spp::events::day({2026, 6, 21}, paris);
    if (day.rise && day.set)
        std::println("sunrise {}  sunset {}  {:.4f} h", day.rise->iso_utc(), day.set->iso_utc(),
                     day.duration_hours);

    // Civil twilight: the Sun's center 6 deg below the horizon, either side of transit.
    const auto dusk = spp::events::crossing(day.transit, paris, {}, spp::events::civil_twilight_deg,
                                            spp::events::Direction::After);
    if (dusk) std::println("civil dusk {}", dusk->iso_utc());
}
```

```
RA 0.000000 h  Dec +0.000111 deg
altitude +29.298435 deg  azimuth 230.094007 deg
sunrise 2026-06-21T03:46:32Z  sunset 2026-06-21T19:58:17Z  16.1959 h
civil dusk 2026-06-21T20:40:32Z
```

## API overview

The public API has two layers. The object namespaces (`sun`, `earth`, `sky`,
`events`) are what most code uses. `spp::model::<theory>` exposes the
underlying theories directly, each named after its source, so which model
produced a number is always explicit.

### `spp::` — core types (`spp/core/`)

| Symbol | Description |
|---|---|
| `Time` | An instant held in UTC, with its DUT1 |
| `Time::from_utc(y, mo, d, h, mi, s [, dut1])` | From a civil UTC date and time; DUT1 is estimated when omitted ([§2.5](Time-and-Delta-T#25-time-scales)) |
| `Time::from_civil(CivilDateTime, dut1)` | Same, from a struct |
| `Time::from_jd(day, frac, dut1)` | From a split Julian Date (normalized) |
| `t.utc()`, `t.ut1()`, `t.tt()` | The instant as `Instant<UTC/UT1/TT>` |
| `t.delta_t()`, `t.dut1()` | ΔT = TT − UT1 and DUT1 = UT1 − UTC, seconds |
| `t.tt_minus_utc()`, `t.dut1_estimated()` | TT − UTC in seconds; whether DUT1 was estimated rather than given |
| `tai_minus_utc(Instant<UTC>)` | TAI − UTC from the leap-second table, or empty outside 1972 – 2027-06-28 |
| `t.decimal_year()` | The year value used to evaluate ΔT |
| `t.shifted(days)` | Another instant, same DUT1 |
| `t.to_civil()`, `t.iso_utc()` | Civil UTC date and time; ISO 8601 rounded to the second |
| `Instant<Scale>` | `{day, frac}` split Julian Date; `days_since_j2000()`, `centuries_since_j2000()` |
| `CivilDate`, `CivilDateTime` | Calendar dates (Julian before 1582-10-15, Gregorian after) |
| `is_gregorian(CivilDate)` | Whether a date is on or after 1582-10-15 |
| `Ecliptic` | `lon_deg`, `lat_deg`, `dist_au` |
| `Equatorial` | `ra_deg`, `dec_deg`, `dist_au`, `ra_hours()` |
| `Horizontal` | `alt_deg`, `az_deg` |
| `Observer` | `lat_deg`, `lon_deg` (East +), `elev_m` |
| `Atmosphere` | `pressure_mbar` (unset: 1010 mbar at sea level, scaled to the observer's elevation), `temp_c` (10), `refraction` (true) |
| `norm360`, `wrap180` | Angle normalization |
| Constants (`spp/core/constants.hpp`) | `deg2rad`, `rad2deg`, `jd_j2000_day`, `days_per_century`, WGS84, solar constants |

> **Known issue (BUG-01).** `Instant<Scale>` is a plain struct and its `frac` must lie in [0, 1). An instant with `frac` outside that range is not rejected: the ephemeris cache extrapolates and can be wrong by up to 218°. Obtain instants from `Time` (`t.tt()`, `t.ut1()`), or normalize `day`/`frac` yourself. See [Known issues](Known-Issues).

### `spp::sun` — the Sun from the geocenter (`spp/sun.hpp`)

| Function | Returns |
|---|---|
| `geometric(Instant<TT>)` | Geometric ecliptic position ([§4](Solar-Position#4-geometric-geocentric-sun)) |
| `apparent_ecliptic(Instant<TT>, Nutation)` | Plus nutation in longitude and aberration ([§7](Solar-Position#7-aberration-and-the-apparent-longitude)) |
| `apparent(Instant<TT> [, Nutation])` | Apparent RA and Dec, true equator and equinox of date ([§8](Solar-Position#8-ecliptic-to-equatorial)) |
| `semidiameter_deg(Instant<TT>)` | Apparent semidiameter, 959.63″ / R |
| `horizontal(Time, Observer [, Atmosphere])` | The Sun in the observer's sky: topocentric azimuth and refracted altitude ([§10](Observer-Corrections)–[§12](Observer-Corrections#12-atmospheric-refraction)) |

### `spp::earth` — Earth orientation (`spp/earth.hpp`)

| Function | Returns |
|---|---|
| `nutation(Instant<TT>)` | `Nutation{dpsi_deg, deps_deg, mean_obliquity_deg, true_obliquity_deg}` ([§5](Solar-Position#5-nutation), [§6](Solar-Position#6-obliquity-of-the-ecliptic)) |
| `mean_obliquity_deg(Instant<TT>)` | ε₀ |
| `delta_t(Time)` | ΔT, seconds ([§2.6](Time-and-Delta-T#26-δt)) |
| `gmst_deg(Instant<UT1>)` | Greenwich mean sidereal time ([§9](Sidereal-Time)) |
| `equation_of_equinoxes_deg(Nutation)` | Δψ cos ε |
| `gast_deg(Instant<UT1>, Nutation)`, `gast_deg(Time)` | Greenwich apparent sidereal time |
| `lst_deg(Instant<UT1>, Nutation, lon)`, `lst_deg(Time, lon)` | Local apparent sidereal time |

### `spp::sky` — the observer's sky (`spp/sky.hpp`)

| Function | Returns |
|---|---|
| `to_equatorial(Ecliptic, true_obliquity_deg)` | Ecliptic → equatorial ([§8](Solar-Position#8-ecliptic-to-equatorial)) |
| `to_horizontal(Equatorial, lat_deg, lst_deg)` | Equatorial → horizontal, geometric ([§11](Observer-Corrections#11-horizontal-coordinates)) |
| `parallax(Equatorial, Observer, lst_deg)` | Geocentric → topocentric ([§10](Observer-Corrections)) |
| `refraction(geometric_alt_deg, Atmosphere)` | Apparent (refracted) altitude ([§12](Observer-Corrections#12-atmospheric-refraction)) |
| `diurnal_aberration(Equatorial, Observer, lst_deg)` | Shift from the observer's rotational velocity, up to 0.32″ ([§10](Observer-Corrections)) |
| `at_elevation(Atmosphere, elev_m)` | The atmosphere with its pressure filled in for an elevation ([§12](Observer-Corrections#12-atmospheric-refraction)) |
| `observe(Equatorial, Observer, lst_deg, Atmosphere)` | Parallax, diurnal aberration, horizontal coordinates and refraction in one call: what the observer sees |

### `spp::events` — events in time (`spp/events.hpp`)

| Symbol | Description |
|---|---|
| `altitude_deg(Time, Observer, Atmosphere)` | Full pipeline: apparent, topocentric, refracted altitude of the Sun's center |
| `transit(approx, lon, cfg)` | Meridian transit near an approximate instant ([§13.3](Events#133-transit)) |
| `crossing(transit, obs, atm, target_alt_deg, dir, cfg)` | Instant the Sun's center reaches a target altitude before or after transit; `nullopt` if it never does within 12 h ([§13.4](Events#134-crossings)) |
| `day(date, obs [, atm, dut1, cfg])` | `Day{date, type, transit, rise, set, duration_hours}` ([§13.2](Events#132-one-day)) |
| `upper_limb_deg` | −16′: the mean sunrise/sunset altitude (`day` uses the actual semidiameter) |
| `civil_twilight_deg`, `nautical_twilight_deg`, `astronomical_twilight_deg` | −6°, −12°, −18° |
| `DayType` | `Normal`, `PolarDay`, `PolarNight` |
| `Direction` | `Before` (rising side), `After` (setting side) |
| `SolverConfig` | `time_tolerance_s` (1e-6), `max_iter` (60) |

### `spp::model` — the theories (`spp/model/`)

| Namespace | Contents |
|---|---|
| `vsop87d` | `earth(t)`: heliocentric L, B, R of the Earth, t in Julian millennia of TT ([§3](Solar-Position)) |
| `iau1980` | `nutation(T)`: Δψ, Δε in arcseconds ([§5](Solar-Position#5-nutation)) |
| `laskar` | `mean_obliquity_deg(T)` ([§6](Solar-Position#6-obliquity-of-the-ecliptic)) |
| `meeus` | Civil date ↔ Julian Date ([§2.2](Time-and-Delta-T#22-civil-date-to-julian-date), [§2.3](Time-and-Delta-T#23-julian-date-to-civil-date)); GMST ([§9](Sidereal-Time)) |
| `espenak_meeus` | `delta_t_seconds(decimal_year)` ([§2.6](Time-and-Delta-T#26-δt)) |
| `saemundsson` | `apparent_altitude_deg(h, pressure, temperature)` ([§12](Observer-Corrections#12-atmospheric-refraction)) |

## Thread safety

All functions are reentrant. The ephemeris cache (see
[Chebyshev earth state](Numerical-Methods#chebyshev-earth-state)) is `thread_local`, so threads
never share or lock it. Each thread that computes positions holds 67 KB of
cache.
