Contents: [Sunrise differs from another source](#why-does-my-sunrise-differ-from-another-source) ·
[Local time](#how-do-i-get-local-time) · [DUT1](#what-is-dut1-and-do-i-need-to-supply-it) ·
[Date range](#which-dates-are-supported) · [Old dates](#how-do-i-enter-dates-before-the-common-era) ·
[Slow first call](#why-is-the-first-call-slow) · [Threads](#is-spp-thread-safe) ·
[Refraction](#which-altitudes-are-refracted) · [Missing sunrise](#why-does-a-day-have-a-sunset-but-no-sunrise) ·
[Leap seconds](#how-are-leap-seconds-handled) · [Elevation](#what-elevation-should-i-use) ·
[Longitude sign](#is-longitude-positive-east-or-west) · [Accuracy](#how-accurate-is-spp) ·
[Moon and planets](#does-spp-compute-the-moon-or-the-planets)

## Why does my sunrise differ from another source?

Four things usually explain it:

1. **The definition.** Standard almanacs (USNO / HMNAO) define sunrise as the Sun's geometric center
   reaching −50′ (−0.8333°): a fixed 34′ horizon refraction plus a fixed 16′ semidiameter. Seasonal++ solves
   for the physical upper limb touching the true horizon (upper limb altitude = 0°), evaluating topocentric
   semidiameter and temperature/pressure-scaled refraction. To reproduce the almanac convention exactly, call
   [`crossing` with refraction disabled](Cookbook#any-altitude-and-the-almanac-convention) for target −50′.
   In Paris on 2026-06-21: almanac convention gives 03:46:57 UTC; physical upper-limb sunrise is 03:46:32 UTC.
2. **The atmosphere.** Refraction near the horizon varies by minutes of time from night to night. Every
   source uses a model; differences of a few seconds between models are normal.
3. **Elevation.** Spp uses the observer's elevation for parallax and for the default pressure, but does
   not lower the horizon for a raised observer (dip). Sources that do will give an earlier sunrise.
4. **Time zone.** Spp prints UTC.

## How do I get local time?

Spp works in UTC: `from_utc` takes UTC and `iso_utc()` prints UTC (the `Z` suffix). Convert with your
time-zone library, or add a fixed offset: `t.shifted(offset_hours / 24.0)` gives the instant whose UTC
reading equals the local reading, which is convenient for printing. Keep computing with the true UTC
instant.

## What is DUT1, and do I need to supply it?

DUT1 = UT1 − UTC: the difference between civil clock time (UTC) and Earth's actual rotation (UT1).
It shifts hour angles by 15″ per second of time. Seasonal++ estimates DUT1 automatically using an
embedded monthly table from IERS EOP 20 C04, staying within 6.7 ms of daily observations. For maximum
precision, pass the latest IERS Bulletin A value explicitly to `Time::from_utc` or `events::day`.
See the [Cookbook](Cookbook#supplying-dut1).

## Which dates are supported?

1000 BC to 3000 AD is the range the accuracy is documented and tested for. The theories themselves
degrade slowly outside it; the main limit far from today is ΔT (TT − UT1), which is known only roughly
in antiquity (hours in 1000 BC, with an uncertainty of many minutes) and is a prediction in the
future.

## How do I enter dates before the Common Era?

Use astronomical year numbering: 1 BC is year 0, 2 BC is year −1, 44 BC is year −43. Dates before
1582-10-15 are in the Julian calendar, dates from then on in the Gregorian calendar, as in history.
See [Historical dates](Cookbook#historical-dates).

## Why is the first call slow?

The ephemeris is served from a cache of 16-day segments. The first instant in a segment builds it from
the full series, which takes about 0.5 ms; every later instant in the same segment costs well under a
microsecond. Work in time order to stay in the cache. See [Performance](Performance).

## Is Spp thread-safe?

Yes. The only mutable state is the ephemeris cache, and it is per thread (`thread_local`), so threads
never share or lock anything. Each thread that computes positions uses about 67 KB. See
[Using several threads](Cookbook#using-several-threads).

## Which altitudes are refracted?

`sun::horizontal`, `events::altitude_deg` and the event functions work with **apparent** (refracted)
altitudes by default. Below a geometric altitude of −2°, refraction fades linearly to zero at −4°, so
twilight altitudes (−6°, −12°, −18°) are geometric. Pass `{.refraction = false}` for geometric
altitudes everywhere.

## Why does a day have a sunset but no sunrise?

Next to polar day. On the last days before it, the Sun rises but does not set within 12 h of transit;
on the first days after it, the Sun sets but was already up 12 h before transit. Such a day is
`Normal` with only one of `rise` and `set`. Always check both `std::optional`s before use. See
[Polar regions](Cookbook#polar-regions).

## How are leap seconds handled?

TT − UTC comes from the IERS leap-second table, known until 2027-06-28. Within a day, UTC is treated as
uniform: 23:59:60 cannot be represented and maps onto 00:00:00 of the next day.

## What elevation should I use?

The height above the WGS84 ellipsoid, in metres. GPS receivers report it directly; heights above sea
level differ from it by up to about 100 m, which changes solar positions by far less than an
arcsecond.

## Is longitude positive East or West?

**East.** Paris is +2.3522, New York is −74.006. Azimuth is measured from North through East
(East = 90°), and the hour angle is positive west of the meridian.

## How accurate is Spp?

The solar position follows VSOP87D (about 1″ over several thousand years) with nutation, aberration and
the FK5 frame. The numerical error of the implementation is far below the model error. The largest
practical uncertainties are atmospheric refraction near the horizon and, far from today, ΔT. See
[Accuracy](Accuracy) and [Known issues](Known-Issues).

## Does Spp compute the Moon or the planets?

No. Spp computes the Sun only.
