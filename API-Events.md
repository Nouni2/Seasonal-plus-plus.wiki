Solar events found by root-finding over time: transit, sunrise, sunset, twilight and any altitude
crossing. Namespace `spp::events`, header `spp/events.hpp`.

| Symbol | Kind |
|---|---|
| [`altitude_deg`](#altitude_deg) | Function: the full pipeline, altitude only |
| [`transit`](#transit) | Function: local meridian transit |
| [`crossing`](#crossing) | Function: when the Sun reaches an altitude |
| [`upper_limb_altitude_deg`](#upper_limb_altitude_deg) | Function: apparent altitude of the upper limb |
| [`upper_limb_crossing`](#upper_limb_crossing) | Function: when the upper limb reaches an altitude |
| [`day`](#day) | Function: transit, sunrise, sunset and day length for a date |
| [`Day`](#day-struct), [`DayType`](#daytype), [`Direction`](#direction), [`SolverConfig`](#solverconfig) | Types |
| [Altitude constants](#altitude-constants) | `upper_limb_deg`, twilight altitudes |

## altitude_deg

```cpp
double altitude_deg(const Time& t, const Observer& obs, const Atmosphere& atm);
```

The apparent, topocentric, refracted altitude of the Sun's center: the same value as
`sun::horizontal(t, obs, atm).alt_deg`. There is no default for `atm`; pass `{}` for the standard
atmosphere.

## transit

```cpp
Time transit(const Time& approx, double lon_east_deg, const SolverConfig& cfg = {});
```

The local meridian transit (the instant the hour angle of the apparent geocentric Sun is zero), refined
from an approximate instant by Newton steps. Converges to below 10⁻⁹° of hour angle (about 0.2 µs),
typically in 3–4 steps from the local-mean-noon guess that `day` uses.

```cpp
spp::events::transit(spp::Time::from_utc(2026, 12, 21, 12, 0, 0.0), 2.3522).iso_utc();
// "2026-12-21T11:48:39Z", the same as events::day's transit
```

The approximate instant must be within about 12 hours of the transit you want.

## crossing

```cpp
std::optional<Time> crossing(const Time& transit, const Observer& obs, const Atmosphere& atm,
                             double target_alt_deg, Direction dir, const SolverConfig& cfg = {});
```

The instant the apparent altitude of the Sun's center reaches `target_alt_deg`, on one side of a
transit: `Direction::Before` (rising side) or `Direction::After` (setting side). The first argument
must be a transit, for example `Day::transit` or the result of `transit`.

Returns `std::nullopt` when the Sun never reaches the target within 12 hours of that transit: the target
is above the Sun's highest altitude, or the Sun never sinks that low.

```cpp
const auto day = spp::events::day({2026, 12, 21}, paris);
spp::events::crossing(day.transit, paris, {}, 30.0, spp::events::Direction::After);   // nullopt: max 17.7°
spp::events::crossing(day.transit, paris, {}, spp::events::civil_twilight_deg,
                      spp::events::Direction::After);                               // civil dusk
```

- With `atm.refraction = false` the target is a geometric altitude; this reproduces the almanac
  convention (target −0.8333°). See the [Cookbook](Cookbook#any-altitude-and-the-almanac-convention).
- The result converges to `cfg.time_tolerance_s` (1 µs by default).

Algorithm: [Events §13.4](Events#134-crossings).

## upper_limb_altitude_deg

```cpp
double upper_limb_altitude_deg(const Time& t, const Observer& obs, const Atmosphere& atm);
```

The apparent, topocentric, refracted altitude of the Sun's upper limb: the topocentric center raised
by the actual semidiameter (959.63" / R at instant `t`), then refracted at that altitude. Throws
`std::invalid_argument` if observer coordinates are non-finite.

## upper_limb_crossing

```cpp
std::optional<Time> upper_limb_crossing(const Time& transit, const Observer& obs, const Atmosphere& atm,
                                        double target_alt_deg, Direction dir, const SolverConfig& cfg = {});
```

The instant the apparent altitude of the Sun's upper limb reaches `target_alt_deg`, on one side of a
transit. Target `0.0` solves for sunrise (`Direction::Before`) or sunset (`Direction::After`). Same
preconditions and convergence as `crossing`. Throws `std::invalid_argument` if observer coordinates or
`target_alt_deg` are non-finite.

## day

```cpp
Day day(const CivilDate& date, const Observer& obs, const Atmosphere& atm = {},
        std::optional<double> dut1_s = std::nullopt, const SolverConfig& cfg = {});
```

Everything about one date at one place:

1. The transit, searched from 12:00 − longitude/15 h UTC on `date` (local mean noon).
2. The day type, from the altitudes at transit and 12 h before and after.
3. Sunrise and sunset: the instants the refracted upper limb touches the horizon (upper limb altitude = 0).
4. The day length: the time above the horizon within the 24 h centered on transit.

`dut1_s` is passed to every instant it creates (estimated when omitted).


## Day (struct)

```cpp
struct Day {
    CivilDate date;
    DayType type;
    Time transit;
    std::optional<Time> rise;
    std::optional<Time> set;
    double duration_hours;
};
```

| Field | Meaning |
|---|---|
| `date` | The date asked for |
| `type` | `Normal`, `PolarDay` or `PolarNight` |
| `transit` | Local solar noon, always present |
| `rise`, `set` | The sunrise and sunset. Empty for polar day and polar night; next to polar day, a `Normal` day can have only one of them |
| `duration_hours` | Time above the horizon in the 24 h centered on transit: 0 for polar night, 24 for polar day. A missing `rise` (or `set`) counts from the start (or to the end) of that window |

Rise and set can fall on the UTC date before or after `date`: `day({2026, 12, 21}, sydney)` has its
sunrise on 2026-12-20 UTC.

## DayType

```cpp
enum class DayType { Normal, PolarDay, PolarNight };
```

- `PolarNight`: the Sun's center is below the sunrise altitude even at transit.
- `PolarDay`: it stays above it 12 h before and 12 h after transit.
- `Normal`: everything else.

## Direction

```cpp
enum class Direction { Before = -1, After = 1 };
```

`Before`: the rising side of transit (morning). `After`: the setting side (evening).

## SolverConfig

```cpp
struct SolverConfig {
    double time_tolerance_s = 1e-6;
    int max_iter = 60;
};
```

Convergence of `transit` and `crossing`. The defaults solve events to 1 µs.

## Altitude constants

```cpp
inline constexpr double upper_limb_deg = -sun_semidiameter_deg;   // -16', the mean
inline constexpr double civil_twilight_deg = -6.0;
inline constexpr double nautical_twilight_deg = -12.0;
inline constexpr double astronomical_twilight_deg = -18.0;
```

Apparent altitudes of the Sun's center, for `crossing`. `events::day` uses the actual semidiameter at
transit rather than `upper_limb_deg`.