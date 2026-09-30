The core vocabulary of Spp: instants in time, calendar dates, coordinates, observers and the
atmosphere. Everything here is in namespace `spp`, from the headers under `spp/core/` (all included by
`spp/spp.hpp`).

Contents: [Time scales](#time-scales) · [Instant](#instant) · [Time](#time) · [tai_minus_utc](#tai_minus_utc) ·
[CivilDate and CivilDateTime](#civildate-and-civildatetime) · [Coordinates](#coordinates) ·
[Observer](#observer) · [Atmosphere](#atmosphere) · [Angles](#angles) · [Constants](#constants)

## Time scales

```cpp
struct UTC {};
struct UT1 {};
struct TT {};
```

Empty tag types that name a time scale. They make `Instant<UTC>`, `Instant<UT1>` and `Instant<TT>`
distinct types, so passing an instant on the wrong scale is a compile error:

| Scale | Meaning | Used for |
|---|---|---|
| `UTC` | Coordinated Universal Time: civil time, with leap seconds | Input and output |
| `UT1` | The Earth's rotation angle expressed as time | Sidereal time, hour angles |
| `TT` | Terrestrial Time: uniform, the time of the ephemeris | Sun position, nutation, obliquity |

See [Time and ΔT](Time-and-Delta-T#25-time-scales) for how they relate.

## Instant

```cpp
template <class Scale>
struct Instant {
    std::int64_t day;   // integer Julian Day
    double frac;        // fraction of the day, in [0, 1); 0.0 is noon

    double days_since_j2000() const;       // (day - 2451545) + frac
    double centuries_since_j2000() const;  // days_since_j2000() / 36525
};
```

A Julian Date split into an integer day and a fraction, so that the fraction keeps full double
precision (about 10 ps) at any date. `frac = 0` is 12:00, as in the Julian Date convention.

You normally get instants from a [`Time`](#time) (`t.utc()`, `t.ut1()`, `t.tt()`), which always
normalizes them.

> **Known issue (BUG-01).** `Instant` is a plain struct and nothing enforces `frac ∈ [0, 1)`. Passing an
> instant with `frac` outside that range to `sun::` or `earth::` functions gives silently wrong results
> (up to 218°). If you build instants by hand, normalize them first. See [Known issues](Known-Issues).

## Time

```cpp
class Time;
```

An instant held in UTC, together with its DUT1 (UT1 − UTC). It is the type most functions take.

### Construction

| Function | Description |
|---|---|
| `static Time from_utc(int year, int month, int day, int hour = 0, int minute = 0, double second = 0.0, std::optional<double> dut1_s = std::nullopt)` | From a civil UTC date and time. |
| `static Time from_civil(const CivilDateTime& utc, std::optional<double> dut1_s = std::nullopt)` | The same, from a struct. |
| `static Time from_jd(std::int64_t day, double frac, std::optional<double> dut1_s = std::nullopt)` | From a split Julian Date on the UTC scale. `frac` may be any value: whole days are carried into `day`. |

- **Calendar:** Julian before 1582-10-15, Gregorian from then on; astronomical year numbering (1 BC is
  year 0). Out-of-range fields are not rejected: they roll over (`from_utc(2026, 2, 30)` is 2026-03-02,
  hour 24 is the next day). Validate input yourself (BUG-05).
- **DUT1:** when `dut1_s` is omitted, it is estimated: from the leap-second table and the ΔT model from
  1972 to 2027-06-28, held at its last value after that, and 0 before 1972. Pass the IERS value (Bulletin
  A) when you have it.

```cpp
auto t = spp::Time::from_jd(2461000, 1.25);   // normalized: t.utc() is {2461001, 0.25}
```

### Instants on each scale

| Function | Returns |
|---|---|
| `Instant<UTC> utc() const` | The instant itself. |
| `Instant<UT1> ut1() const` | UTC + DUT1. |
| `Instant<TT> tt() const` | UTC + (TT − UTC). |

### Offsets

| Function | Returns (seconds) |
|---|---|
| `double tt_minus_utc() const` | TT − UTC. Exact from 1972-01-01 to 2027-06-28 (32.184 s + TAI − UTC from the leap-second table); DUT1 + ΔT elsewhere. |
| `double delta_t() const` | ΔT = TT − UT1. |
| `double dut1() const` | DUT1 = UT1 − UTC, as supplied or estimated. |
| `bool dut1_estimated() const` | Whether DUT1 was estimated rather than supplied. |
| `double decimal_year() const` | The year value used to evaluate the ΔT model: 2000 + Julian years since 2000-01-01 12:00 UTC. |

### Arithmetic and output

| Function | Description |
|---|---|
| `Time shifted(double days) const` | Another instant, `days` later (negative for earlier). Whole days go to the integer part, so any shift keeps full precision. A supplied DUT1 is kept; an estimated one is re-estimated. |
| `CivilDateTime to_civil() const` | The UTC civil date and time, with unrounded seconds. |
| `std::string iso_utc() const` | `"YYYY-MM-DDTHH:MM:SSZ"`, rounded to the nearest second. 23:59:59.7 correctly becomes 00:00:00 of the next day. |

```cpp
auto t = spp::Time::from_utc(2026, 1, 1, 23, 59, 59.7);
t.iso_utc();          // "2026-01-02T00:00:00Z"
t.to_civil().second;  // 59.7
```

**Leap seconds:** UTC is treated as uniform within each day; 23:59:60 has no representation of its own
and maps onto 00:00:00 of the next day.

## tai_minus_utc

```cpp
std::optional<double> tai_minus_utc(Instant<UTC> t);
```

TAI − UTC in seconds from the IERS leap-second table: 10 s from 1972-01-01 up to 37 s from 2017-01-01.
Empty before 1972-01-01 and from 2027-06-28 (the date up to which the table is known).

```cpp
spp::tai_minus_utc(spp::Time::from_utc(2026, 1, 1).utc());   // 37
spp::tai_minus_utc(spp::Time::from_utc(1960, 1, 1).utc());   // empty
```

## CivilDate and CivilDateTime

```cpp
struct CivilDate {
    int year;
    int month;   // 1..12
    int day;     // 1..31
};

struct CivilDateTime {
    int year, month, day;
    int hour = 0;
    int minute = 0;
    double second = 0.0;
    CivilDate date() const;
};

bool is_gregorian(const CivilDate& d);   // on or after 1582-10-15
```

Calendar dates: Julian calendar before 1582-10-15, Gregorian from that date on. Astronomical year
numbering: 1 BC is year 0, 2 BC is year −1. `events::day` takes a `CivilDate`.

## Coordinates

All angles are in degrees; distances in astronomical units.

```cpp
struct Ecliptic {       // ecliptic of date
    double lon_deg;     // longitude λ
    double lat_deg;     // latitude β
    double dist_au = 1.0;
};

struct Equatorial {     // equator of date
    double ra_deg;      // right ascension α, degrees
    double dec_deg;     // declination δ
    double dist_au = 1.0;
    double ra_hours() const;   // ra_deg / 15
};

struct Horizontal {     // local horizon
    double alt_deg;     // altitude above the horizon
    double az_deg;      // azimuth from North, increasing East
};
```

## Observer

```cpp
struct Observer {
    double lat_deg;        // geodetic latitude, positive North
    double lon_deg;        // longitude, positive East
    double elev_m = 0.0;   // height above the WGS84 ellipsoid, metres
};
```

Longitude is **positive East**: Paris is `+2.3522`, New York is `−74.006`. The elevation sets the
observer's position for parallax and, when no pressure is given, the atmospheric pressure used for
refraction.

## Atmosphere

```cpp
struct Atmosphere {
    std::optional<double> pressure_mbar = std::nullopt;
    double temp_c = 10.0;
    bool refraction = true;
};
```

| Field | Default | Meaning |
|---|---|---|
| `pressure_mbar` | unset | Surface pressure. Unset: the standard 1010 mbar scaled to the observer's elevation with the International Standard Atmosphere (792 mbar at 2,000 m). |
| `temp_c` | 10 °C | Surface temperature. |
| `refraction` | `true` | `false` gives geometric (airless) altitudes. |

```cpp
spp::sun::horizontal(t, obs);                                    // standard atmosphere
spp::sun::horizontal(t, obs, {.pressure_mbar = 985.0, .temp_c = 25.0});
spp::sun::horizontal(t, obs, {.refraction = false});             // geometric
```

## Angles

```cpp
double norm360(double deg);   // into [0, 360)
double wrap180(double deg);   // into [-180, 180)
```

Header `spp/core/angles.hpp`. Both are `inline`; see [Building](Building#using-spp-from-another-project)
about fast-math. `norm360` can return exactly 360 for inputs a hair below 0 (BUG-04).

## Constants

Header `spp/core/constants.hpp`, all `inline constexpr double` unless noted.

| Constant | Value | Meaning |
|---|---|---|
| `pi`, `two_pi` | π, 2π | |
| `deg2rad`, `rad2deg` | π/180, 180/π | |
| `hours2deg` | 15 | Degrees per hour of right ascension or hour angle |
| `jd_j2000_day` (`long long`) | 2451545 | JD of J2000.0 (2000-01-01 12:00 TT) |
| `days_per_century` | 36525 | Julian century |
| `seconds_per_day` | 86400 | |
| `jd_gregorian_start` (`long long`) | 2299161 | JD of 1582-10-15 |
| `wgs84_a_m` | 6378137 | WGS84 equatorial radius, m |
| `wgs84_f` | 1/298.257223563 | WGS84 flattening |
| `earth_rotation_rad_s` | 7.292115e-5 | Earth's sidereal rotation rate |
| `speed_of_light_m_s` | 299792458 | |
| `sun_aberration_arcsec` | 20.4898 | Annual aberration constant for the Sun (divided by R) |
| `sun_parallax_arcsec` | 8.794 | Solar horizontal parallax at 1 AU |
| `sun_radius_arcsec` | 959.63 | Solar semidiameter at 1 AU |
| `sun_semidiameter_deg` | 16/60 | Mean semidiameter (almanac convention) |
