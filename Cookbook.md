Worked examples for common tasks. Every program on this page is complete: it compiles as is
against Spp 1.0.1 (C++23, for `std::println`), and the output shown is what it prints.

To build one, put it in a project like the one in [Getting started](Getting-Started), or compile it
directly:

```powershell
g++ -std=c++23 -O2 -I D:\libs\spp-1.0.1\include example.cpp D:\libs\spp-1.0.1\lib\libspp.a -lstdc++exp -o example
```

All times are UTC. The observer is Paris (48.8566° N, 2.3522° E, 35 m) unless stated otherwise.

1. [The Sun's position at an instant](#the-suns-position-at-an-instant)
2. [Supplying DUT1](#supplying-dut1)
3. [A month of sunrises and sunsets (CSV)](#a-month-of-sunrises-and-sunsets-csv)
4. [Civil, nautical and astronomical twilight](#civil-nautical-and-astronomical-twilight)
5. [Any altitude, and the almanac convention](#any-altitude-and-the-almanac-convention)
6. [Altitude and azimuth through a day](#altitude-and-azimuth-through-a-day)
7. [The equation of time](#the-equation-of-time)
8. [Many observers at one instant](#many-observers-at-one-instant)
9. [Historical dates](#historical-dates)
10. [Polar regions](#polar-regions)
11. [Using several threads](#using-several-threads)

## The Sun's position at an instant

Apparent right ascension and declination (geocentric, true equator and equinox of date), then what an observer sees: refracted altitude and azimuth. Passing `{.refraction = false}` gives the geometric (airless) altitude.

```cpp
#include <print>
#include "spp/spp.hpp"

int main() {
    const auto t = spp::Time::from_utc(2026, 6, 21, 10, 0, 0.0);   // UTC
    const spp::Observer paris{48.8566, 2.3522, 35.0};              // lat, lon (East +), metres

    const spp::Equatorial eq = spp::sun::apparent(t.tt());
    std::println("RA   {:.6f} h   Dec {:+.6f} deg   R {:.8f} AU", eq.ra_hours(), eq.dec_deg, eq.dist_au);

    const spp::Horizontal sky = spp::sun::horizontal(t, paris);
    std::println("alt  {:+.6f} deg   az  {:.6f} deg", sky.alt_deg, sky.az_deg);

    const spp::Horizontal airless = spp::sun::horizontal(t, paris, {.refraction = false});
    std::println("geometric alt {:+.6f} deg (refraction adds {:.2f}\")", airless.alt_deg,
                 (sky.alt_deg - airless.alt_deg) * 3600.0);

    std::println("semidiameter {:.2f}'", spp::sun::semidiameter_deg(t.tt()) * 60.0);
}
```

Output:

```text
RA   6.004600 h   Dec +23.437919 deg   R 1.01619783 AU
alt  +56.320149 deg   az  128.830224 deg
geometric alt +56.308902 deg (refraction adds 40.49")
semidiameter 15.74'
```

- `t.tt()` is Terrestrial Time, the scale of the ephemeris; `sun::horizontal` takes the `Time` itself because it also needs UT1 for the Earth's rotation.
- Azimuth is measured from North through East: 128.8° is south-east.
- The semidiameter varies from 15.73′ (early July) to 16.27′ (early January).

## Supplying DUT1

DUT1 = UT1 − UTC is the Earth-rotation correction. Spp estimates it when you don't pass one. For the best hour angles, pass the value from IERS Bulletin A as the last argument of `Time::from_utc` (or `from_jd`, `from_civil`, `events::day`).

```cpp
#include <print>
#include "spp/spp.hpp"

int main() {
    const spp::Observer paris{48.8566, 2.3522, 35.0};
    const auto estimated = spp::Time::from_utc(2026, 6, 21, 10, 0, 0.0);
    const auto supplied = spp::Time::from_utc(2026, 6, 21, 10, 0, 0.0, 0.05);   // DUT1 from IERS Bulletin A

    for (const auto& t : {estimated, supplied}) {
        const auto h = spp::sun::horizontal(t, paris);
        std::println("DUT1 {:+.4f} s ({})  TT-UTC {:.3f} s  alt {:+.6f}  az {:.6f}", t.dut1(),
                     t.dut1_estimated() ? "estimated" : "supplied ", t.tt_minus_utc(), h.alt_deg, h.az_deg);
    }
}
```

Output:

```text
DUT1 +0.0649 s (estimated)  TT-UTC 69.184 s  alt +56.320149  az 128.830224
DUT1 +0.0500 s (supplied )  TT-UTC 69.184 s  alt +56.320118  az 128.830139
```

- A difference of 0.0149 s in DUT1 moves the azimuth by 0.31″ here: the Earth turns 15″ per second.
- TT − UTC does not change: from 1972 to 2027-06-28 it comes exactly from the leap-second table.
- Estimated DUT1 is interpolated from the monthly IERS table; pass Bulletin A values explicitly if sub-millisecond precision is required.

## A month of sunrises and sunsets (CSV)

`events::day` for each date gives transit, sunrise, sunset and day length. Always check `rise` and `set` before use: near the polar circles either can be missing.

```cpp
#include <print>
#include "spp/spp.hpp"

int main() {
    const spp::Observer paris{48.8566, 2.3522, 35.0};
    std::println("date,sunrise_utc,transit_utc,sunset_utc,day_length_h");
    for (int d = 1; d <= 30; ++d) {
        const auto day = spp::events::day({2026, 6, d}, paris);
        if (!day.rise || !day.set) continue;   // never happens in Paris, but check before use
        std::println("2026-06-{:02d},{},{},{},{:.4f}", d, day.rise->iso_utc(), day.transit.iso_utc(),
                     day.set->iso_utc(), day.duration_hours);
    }
}
```

Output:

```text
date,sunrise_utc,transit_utc,sunset_utc,day_length_h
2026-06-01,2026-06-01T03:51:18Z,2026-06-01T11:48:26Z,2026-06-01T19:46:06Z,15.9132
2026-06-02,2026-06-02T03:50:39Z,2026-06-02T11:48:35Z,2026-06-02T19:47:03Z,15.9402
2026-06-03,2026-06-03T03:50:01Z,2026-06-03T11:48:45Z,2026-06-03T19:47:58Z,15.9659
2026-06-04,2026-06-04T03:49:27Z,2026-06-04T11:48:55Z,2026-06-04T19:48:52Z,15.9904
2026-06-05,2026-06-05T03:48:55Z,2026-06-05T11:49:05Z,2026-06-05T19:49:43Z,16.0135
…
2026-06-30,2026-06-30T03:50:07Z,2026-06-30T11:54:17Z,2026-06-30T19:58:11Z,16.1344
```

- Days are computed in date order, which keeps the ephemeris cache warm (see [Performance](Performance)).
- The date is the civil date at the observer: `events::day` searches around 12:00 − longitude/15 h UTC on that date, so events can fall on the neighbouring UTC date (for example Sydney's sunrise).

## Civil, nautical and astronomical twilight

Twilight begins and ends when the Sun's center is 6°, 12° or 18° below the horizon. Use `events::crossing` from the day's transit, `Before` for dawn and `After` for dusk.

```cpp
#include <optional>
#include <print>
#include <string>
#include "spp/spp.hpp"

namespace ev = spp::events;

std::string show(const std::optional<spp::Time>& t) { return t ? t->iso_utc() : std::string("(none)"); }

int main() {
    const spp::Observer paris{48.8566, 2.3522, 35.0};
    const auto day = ev::day({2026, 3, 20}, paris);

    struct Kind {
        const char* name;
        double altitude;
    };
    for (const Kind k : {Kind{"civil", ev::civil_twilight_deg}, Kind{"nautical", ev::nautical_twilight_deg},
                         Kind{"astronomical", ev::astronomical_twilight_deg}}) {
        const auto dawn = ev::crossing(day.transit, paris, {}, k.altitude, ev::Direction::Before);
        const auto dusk = ev::crossing(day.transit, paris, {}, k.altitude, ev::Direction::After);
        std::println("{:<13} dawn {}  dusk {}", k.name, show(dawn), show(dusk));
    }
}
```

Output:

```text
civil         dawn 2026-03-20T05:22:16Z  dusk 2026-03-20T18:34:47Z
nautical      dawn 2026-03-20T04:45:14Z  dusk 2026-03-20T19:11:58Z
astronomical  dawn 2026-03-20T04:07:00Z  dusk 2026-03-20T19:50:24Z
```

- The result is a `std::optional`: at high latitudes in summer the Sun may never get 18° below the horizon, and there is then no astronomical dawn or dusk.
- Below −4° Spp applies no refraction, so twilight altitudes are geometric.

## Any altitude, and the almanac convention

`events::crossing` finds when the Sun's center reaches any apparent altitude. With refraction disabled, it solves for a geometric altitude, which reproduces the almanac convention (center at −0.8333°).

```cpp
#include <print>
#include "spp/spp.hpp"

namespace ev = spp::events;

int main() {
    const spp::Observer paris{48.8566, 2.3522, 35.0};
    const auto day = ev::day({2026, 6, 21}, paris);

    // The Sun's center at +10 degrees apparent altitude, morning and evening.
    const auto up10 = ev::crossing(day.transit, paris, {}, 10.0, ev::Direction::Before);
    const auto down10 = ev::crossing(day.transit, paris, {}, 10.0, ev::Direction::After);
    std::println("+10 deg   morning {}  evening {}", up10->iso_utc(), down10->iso_utc());

    // The almanac convention: geometric altitude of the center at -0.8333 deg, no refraction.
    const spp::Atmosphere airless{.refraction = false};
    const auto rise = ev::crossing(day.transit, paris, airless, -50.0 / 60.0, ev::Direction::Before);
    const auto set = ev::crossing(day.transit, paris, airless, -50.0 / 60.0, ev::Direction::After);
    std::println("almanac   sunrise {}  sunset  {}", rise->iso_utc(), set->iso_utc());
    std::println("Spp day   sunrise {}  sunset  {}", day.rise->iso_utc(), day.set->iso_utc());
}
```

Output:

```text
+10 deg   morning 2026-06-21T05:03:37Z  evening 2026-06-21T18:41:12Z
almanac   sunrise 2026-06-21T03:46:57Z  sunset  2026-06-21T19:57:52Z
Spp day   sunrise 2026-06-21T03:46:32Z  sunset  2026-06-21T19:58:17Z
```

- Spp 1.0.1 solves for the true refracted upper limb touching the horizon. Offsets from the -0.8333° almanac convention at sea level are typically 1.3–5.2 s due to atmospheric and semidiameter modeling.

## Altitude and azimuth through a day

Sample `sun::horizontal` at regular intervals. `Time::shifted(days)` moves an instant by any number of days (fractions allowed) without losing precision.

```cpp
#include <print>
#include "spp/spp.hpp"

int main() {
    const spp::Observer paris{48.8566, 2.3522, 35.0};
    const auto start = spp::Time::from_utc(2026, 12, 21);   // 00:00 UTC
    for (int h = 0; h < 24; h += 2) {
        const auto t = start.shifted(h / 24.0);
        const auto sky = spp::sun::horizontal(t, paris);
        std::println("{}  alt {:+7.3f}  az {:7.3f}", t.iso_utc(), sky.alt_deg, sky.az_deg);
    }
}
```

Output:

```text
2026-12-21T00:00:00Z  alt -64.476  az   6.180
2026-12-21T02:00:00Z  alt -53.750  az  57.406
2026-12-21T04:00:00Z  alt -35.082  az  86.264
2026-12-21T06:00:00Z  alt -15.626  az 107.915
2026-12-21T08:00:00Z  alt  +1.911  az 129.553
2026-12-21T10:00:00Z  alt +13.810  az 154.464
2026-12-21T12:00:00Z  alt +17.711  az 182.731
2026-12-21T14:00:00Z  alt +12.064  az 210.561
2026-12-21T16:00:00Z  alt  -0.663  az 234.724
2026-12-21T18:00:00Z  alt -19.215  az 256.035
2026-12-21T20:00:00Z  alt -38.794  az 278.302
2026-12-21T22:00:00Z  alt -56.759  az 310.053
```

- On the December solstice in Paris the Sun culminates at 17.7°.
- Negative altitudes are below the horizon.

## The equation of time

The equation of time is apparent solar time minus mean solar time. On the Greenwich meridian the Sun transits at 12:00 − EoT, so the transit instant gives it directly.

```cpp
#include <print>
#include "spp/spp.hpp"

// Equation of time = apparent solar time - mean solar time. On the Greenwich meridian the
// Sun transits at 12:00 - EoT (UT), so the equation of time follows from the transit instant.
int main() {
    const spp::Observer greenwich{51.4769, 0.0, 0.0};
    for (int month = 1; month <= 12; ++month) {
        const auto day = spp::events::day({2026, month, 1}, greenwich);
        const auto c = day.transit.to_civil();
        const double transit_hours = c.hour + c.minute / 60.0 + c.second / 3600.0;
        std::println("2026-{:02d}-01  transit {}  EoT {:+6.2f} min", month, day.transit.iso_utc(),
                     (12.0 - transit_hours) * 60.0);
    }
}
```

Output:

```text
2026-01-01  transit 2026-01-01T12:03:34Z  EoT  -3.56 min
2026-02-01  transit 2026-02-01T12:13:33Z  EoT -13.54 min
2026-03-01  transit 2026-03-01T12:12:17Z  EoT -12.29 min
2026-04-01  transit 2026-04-01T12:03:50Z  EoT  -3.83 min
2026-05-01  transit 2026-05-01T11:57:05Z  EoT  +2.92 min
2026-06-01  transit 2026-06-01T11:57:50Z  EoT  +2.16 min
2026-07-01  transit 2026-07-01T12:03:54Z  EoT  -3.89 min
2026-08-01  transit 2026-08-01T12:06:21Z  EoT  -6.36 min
2026-09-01  transit 2026-09-01T12:00:00Z  EoT  -0.01 min
2026-10-01  transit 2026-10-01T11:49:39Z  EoT +10.34 min
2026-11-01  transit 2026-11-01T11:43:35Z  EoT +16.42 min
2026-12-01  transit 2026-12-01T11:49:00Z  EoT +11.00 min
```

- The extremes are about −14 min (mid-February) and +16 min (early November).
- The transit is in UTC while mean solar time follows UT1; the difference, DUT1 (below 0.1 s here), does not show at this precision.

## Many observers at one instant

Nutation and the apparent Sun depend only on the instant. Compute them once, then only the observer's part (local sidereal time and `sky::observe`) for each place. The results are bit-identical to calling `sun::horizontal` per observer.

```cpp
#include <print>
#include "spp/spp.hpp"

// The geocentric part (nutation, apparent Sun) depends only on the instant. Compute it once,
// then only the observer-specific part for each observer.
int main() {
    const auto t = spp::Time::from_utc(2026, 6, 21, 12, 0, 0.0);
    const auto tt = t.tt();
    const auto ut1 = t.ut1();
    const auto nut = spp::earth::nutation(tt);
    const spp::Equatorial sun = spp::sun::apparent(tt, nut);

    const spp::Observer cities[] = {{48.8566, 2.3522, 35.0}, {51.5074, -0.1278, 11.0}, {40.4168, -3.7038, 667.0},
                                    {52.5200, 13.4050, 34.0}, {41.9028, 12.4964, 21.0}};
    for (const auto& obs : cities) {
        const auto sky = spp::sky::observe(sun, obs, spp::earth::lst_deg(ut1, nut, obs.lon_deg), {});
        const auto ref = spp::sun::horizontal(t, obs);   // the one-call version, for comparison
        std::println("lat {:8.4f} lon {:8.4f}  alt {:+.6f}  az {:.6f}  same as sun::horizontal: {}", obs.lat_deg,
                     obs.lon_deg, sky.alt_deg, sky.az_deg, sky.alt_deg == ref.alt_deg && sky.az_deg == ref.az_deg);
    }
}
```

Output:

```text
lat  48.8566 lon   2.3522  alt +64.544094  az 184.053288  same as sun::horizontal: true
lat  51.5074 lon  -0.1278  alt +61.934775  az 178.865443  same as sun::horizontal: true
lat  40.4168 lon  -3.7038  alt +72.668147  az 167.099916  same as sun::horizontal: true
lat  52.5200 lon  13.4050  alt +59.294251  az 203.739848  same as sun::horizontal: true
lat  41.9028 lon  12.4964  alt +68.991245  az 212.262108  same as sun::horizontal: true
```

- This is the pattern for maps and grids: the per-observer part is a fraction of the full cost.

## Historical dates

Dates before 1582-10-15 are in the Julian calendar, and years use astronomical numbering: 1 BC is year 0, 44 BC is year −43.

```cpp
#include <print>
#include "spp/spp.hpp"

// 15 March 44 BC (astronomical year -43), Rome. Julian calendar; DUT1 is 0 before 1972,
// and TT - UT1 (Delta T) comes from the long-term model.
int main() {
    const spp::Observer rome{41.8925, 12.4853, 30.0};
    const auto day = spp::events::day({-43, 3, 15}, rome);
    std::println("transit {}  sunrise {}  sunset {}", day.transit.iso_utc(), day.rise->iso_utc(), day.set->iso_utc());
    std::println("Delta T {:.0f} s ({:.2f} h)  DUT1 {:.1f} s", day.transit.delta_t(), day.transit.delta_t() / 3600.0,
                 day.transit.dut1());
}
```

Output:

```text
transit -043-03-15T11:20:46Z  sunrise -043-03-15T05:27:21Z  sunset -043-03-15T17:14:53Z
Delta T 11024 s (3.06 h)  DUT1 0.0 s
```

- Before 1972, DUT1 is taken as 0 and TT − UT1 (ΔT) comes from the long-term model: over 3 hours in 44 BC, with an uncertainty of many minutes. Event times that far back are only as good as ΔT.
- Negative years print using expanded 4-digit ISO 8601 format (e.g. `-0043`).

## Polar regions

Above the polar circles, `Day::type` is `PolarDay` or `PolarNight` for part of the year, and next to polar day a normal day can have a sunset but no sunrise (or the reverse).

```cpp
#include <print>
#include "spp/spp.hpp"

namespace ev = spp::events;

const char* name(ev::DayType t) {
    switch (t) {
        case ev::DayType::Normal: return "Normal";
        case ev::DayType::PolarDay: return "PolarDay";
        case ev::DayType::PolarNight: return "PolarNight";
    }
    return "?";
}

// The days where the day type changes over 2026 in Tromsø.
int main() {
    const spp::Observer tromso{69.6492, 18.9553, 0.0};
    auto t = spp::Time::from_utc(2026, 1, 1);
    ev::DayType previous{};
    for (int i = 0; i < 365; ++i, t = t.shifted(1.0)) {
        const auto c = t.to_civil();
        const auto day = ev::day({c.year, c.month, c.day}, tromso);
        if (i == 0 || day.type != previous)
            std::println("{:04d}-{:02d}-{:02d}  {:<10}  rise {:<20}  set {:<20}  {:.2f} h", c.year, c.month, c.day,
                         name(day.type), day.rise ? day.rise->iso_utc() : "-", day.set ? day.set->iso_utc() : "-",
                         day.duration_hours);
        previous = day.type;
    }
}
```

Output:

```text
2026-01-01  PolarNight  rise -                     set -                     0.00 h
2026-01-15  Normal      rise 2026-01-15T10:22:42Z  set 2026-01-15T11:25:08Z  1.04 h
2026-05-18  PolarDay    rise -                     set -                     24.00 h
2026-07-26  Normal      rise -                     set 2026-07-26T22:17:41Z  23.45 h
2026-11-28  PolarNight  rise -                     set -                     0.00 h
```

- On 2026-07-26 in Tromsø the Sun sets at 22:17:41 UTC but was already up 12 h before transit: there is no sunrise that day, and the 23.45 h of daylight count from the start of the window.
- At exactly ±90° latitude, solar altitude depends entirely on seasonal declination; day classification handles equinoctial transitions consistently.

## Using several threads

Every thread has its own ephemeris cache, so Spp needs no locking and threads never share state. Give each thread its own range of work.

```cpp
#include <print>
#include <thread>
#include <vector>
#include "spp/spp.hpp"

// Each thread has its own ephemeris cache, so threads need no locking. Here: total daylight
// hours in 2026 for several latitudes, one thread per latitude.
double yearly_daylight(double lat) {
    double hours = 0.0;
    auto t = spp::Time::from_utc(2026, 1, 1);
    for (int i = 0; i < 365; ++i, t = t.shifted(1.0)) {
        const auto c = t.to_civil();
        hours += spp::events::day({c.year, c.month, c.day}, {lat, 0.0}).duration_hours;
    }
    return hours;
}

int main() {
    const double lats[] = {0.0, 30.0, 45.0, 60.0, 75.0};
    double results[5] = {};
    {
        std::vector<std::jthread> pool;
        for (int i = 0; i < 5; ++i) pool.emplace_back([&, i] { results[i] = yearly_daylight(lats[i]); });
    }   // the jthreads join here
    for (int i = 0; i < 5; ++i)
        std::println("lat {:4.0f}  {:7.1f} h of daylight in 2026  (same as single-threaded: {})", lats[i], results[i],
                     results[i] == yearly_daylight(lats[i]));
}
```

Output:

```text
lat    0   4425.4 h of daylight in 2026  (same as single-threaded: true)
lat   30   4444.8 h of daylight in 2026  (same as single-threaded: true)
lat   45   4467.9 h of daylight in 2026  (same as single-threaded: true)
lat   60   4527.8 h of daylight in 2026  (same as single-threaded: true)
lat   75   4587.8 h of daylight in 2026  (same as single-threaded: true)
```

- Each thread that computes positions holds about 67 KB of cache.
- Results do not depend on the thread count: they are bit-identical to the single-threaded run.

## Performance tips

- **Work in time order.** The ephemeris is served from a cache of 16-day segments. Consecutive dates
  reuse it; a far-away date builds a new segment first (about 0.5 ms). See [Performance](Performance).
- **Share the geocentric part** across observers at the same instant ([recipe 8](#many-observers-at-one-instant)).
- **One thread per independent range** ([recipe 11](#using-several-threads)); threads never contend.
- **Build in Release.** A configure without a build type compiles without optimization.
