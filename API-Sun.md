The Sun: its geocentric position, and its place in an observer's sky. Namespace `spp::sun`, header
`spp/sun.hpp`.

| Function | Returns |
|---|---|
| [`geometric`](#geometric) | Geometric ecliptic position (FK5) |
| [`apparent_ecliptic`](#apparent_ecliptic) | Apparent ecliptic position |
| [`apparent`](#apparent) | Apparent right ascension and declination |
| [`semidiameter_deg`](#semidiameter_deg) | Apparent semidiameter |
| [`horizontal`](#horizontal) | Topocentric, refracted altitude and azimuth |

## geometric

```cpp
Ecliptic geometric(Instant<TT> t);
```

The geometric geocentric position of the Sun: the VSOP87D heliocentric Earth reflected through the
origin (λ = L + 180°, β = −B, same distance), rotated from the VSOP87 dynamical frame to FK5
(Meeus 25.9). No nutation, no aberration. `lon_deg` in [0, 360).

Theory: [Solar position §3–4](Solar-Position).

## apparent_ecliptic

```cpp
Ecliptic apparent_ecliptic(Instant<TT> t, const earth::Nutation& n);
```

The apparent ecliptic position: the geometric longitude plus the nutation in longitude Δψ, minus the
annual aberration 20.4898″/R. The latitude is unchanged. Pass the nutation from
[`earth::nutation`](API-Earth#nutation) at the same instant.

Theory: [Solar position §7](Solar-Position#7-aberration-and-the-apparent-longitude).

## apparent

```cpp
Equatorial apparent(Instant<TT> t, const earth::Nutation& n);
Equatorial apparent(Instant<TT> t);   // computes the nutation itself
```

The apparent geocentric right ascension and declination, referred to the true equator and equinox of
date: `apparent_ecliptic` rotated by the true obliquity ε = ε₀ + Δε. `ra_deg` in [0, 360),
`ra_hours()` for hours.

Use the two-argument form when you also need the nutation for sidereal time, so both use the same
values:

```cpp
const auto tt = t.tt();
const auto n = spp::earth::nutation(tt);
const auto sun = spp::sun::apparent(tt, n);
const double lst = spp::earth::lst_deg(t.ut1(), n, observer.lon_deg);
```

Theory: [Solar position §8](Solar-Position#8-ecliptic-to-equatorial).

## semidiameter_deg

```cpp
double semidiameter_deg(Instant<TT> t);
```

The apparent geocentric semidiameter of the Sun, 959.63″/R, in degrees: 15.73′ in early July, 16.27′
in early January. `events::day` uses it at transit for sunrise and sunset.

## horizontal

```cpp
Horizontal horizontal(const Time& t, const Observer& obs, const Atmosphere& atm = {});
```

What the observer sees: the full pipeline from the apparent Sun through local sidereal time,
topocentric parallax, diurnal aberration and horizontal coordinates to refraction. Returns the refracted
altitude and the azimuth (from North, increasing East).

It takes a `Time`, not an `Instant`, because it needs two scales: TT for the Sun and UT1 for the
Earth's rotation.

```cpp
const auto sky = spp::sun::horizontal(spp::Time::from_utc(2026, 6, 21, 10, 0, 0.0), {48.8566, 2.3522, 35.0});
// sky.alt_deg = 56.320149, sky.az_deg = 128.830224
```

For many observers at the same instant, compute the geocentric part once and call
[`sky::observe`](API-Sky#observe) per observer; see the [Cookbook](Cookbook#many-observers-at-one-instant).
The results are bit-identical.

**Cost:** about 0.4 µs with a warm ephemeris cache; see [Performance](Performance).
