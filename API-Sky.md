The observer's sky: frame transforms and the corrections that depend on where the observer stands.
Namespace `spp::sky`, header `spp/sky.hpp`. All functions are pure: no cache, no state.

| Function | Does |
|---|---|
| [`to_equatorial`](#to_equatorial) | Ecliptic → equatorial |
| [`to_horizontal`](#to_horizontal) | Equatorial → horizontal, geometric |
| [`parallax`](#parallax) | Geocentric → topocentric |
| [`diurnal_aberration`](#diurnal_aberration) | Shift from the observer's rotational velocity |
| [`at_elevation`](#at_elevation) | Fills in the pressure for an elevation |
| [`refraction`](#refraction) | Geometric → apparent altitude |
| [`observe`](#observe) | All of the above: what the observer sees |

## to_equatorial

```cpp
Equatorial to_equatorial(const Ecliptic& ecl, double true_obliquity_deg);
```

Rotates ecliptic coordinates into equatorial coordinates about the equinox direction by the obliquity.
Pass the **true** obliquity (`Nutation::true_obliquity_deg`) for apparent places. `ra_deg` in
[0, 360); the distance is copied.

## to_horizontal

```cpp
Horizontal to_horizontal(const Equatorial& eq, double lat_deg, double lst_deg);
```

Equatorial → horizontal coordinates for a geodetic latitude and a local sidereal time. Purely
geometric: no parallax, no refraction. Azimuth from North, increasing East, in [0, 360).

## parallax

```cpp
Equatorial parallax(const Equatorial& geocentric, const Observer& obs, double lst_deg);
```

Converts a geocentric position into the topocentric position seen by the observer, with the observer
on the WGS84 ellipsoid at their elevation (Meeus 40.2 and 40.3, with `atan2`). For the Sun, the shift is
at most 8.8″, almost all of it in altitude.

## diurnal_aberration

```cpp
Equatorial diurnal_aberration(const Equatorial& topocentric, const Observer& obs, double lst_deg);
```

The shift toward the east point caused by the observer's velocity from the Earth's rotation: at most
0.32″/cos δ. Apply it to a topocentric position.

## at_elevation

```cpp
Atmosphere at_elevation(const Atmosphere& atm, double elev_m);
```

Returns `atm` with its pressure filled in. If `atm.pressure_mbar` is already set, `atm` is returned
unchanged. Otherwise the pressure is the standard 1010 mbar scaled to `elev_m` with the International
Standard Atmosphere:

```cpp
*spp::sky::at_elevation({}, 2000.0).pressure_mbar;   // 792.4
```

## refraction

```cpp
double refraction(double geometric_alt_deg, const Atmosphere& atm);
```

The apparent (refracted) altitude for a geometric altitude, with the Saemundsson formula scaled for
pressure and temperature. Returns the input unchanged if `atm.refraction` is `false`.

- An **unset pressure is taken as 1010 mbar (sea level)** here; `refraction` does not know the
  observer's elevation. Use `at_elevation` first, or [`observe`](#observe), which does it for you.
- Below −2° the refraction fades linearly to zero at −4°, so the apparent altitude stays continuous and
  twilight altitudes (−6° and lower) are geometric.

```cpp
(spp::sky::refraction(0.0, {}) - 0.0) * 60.0;   // 28.98 arcminutes at the horizon
```

Theory: [Observer corrections §12](Observer-Corrections#12-atmospheric-refraction).

## observe

```cpp
Horizontal observe(const Equatorial& geocentric, const Observer& obs, double lst_deg, const Atmosphere& atm);
```

What the observer sees, in one call: `parallax`, then `diurnal_aberration`, then `to_horizontal`, then
`refraction` with the pressure at the observer's elevation (`at_elevation`). `geocentric` is an
**apparent** geocentric position, for example from `sun::apparent`.

This is the per-observer half of `sun::horizontal`. Computing `sun::apparent` and the nutation once and
calling `observe` for each observer gives bit-identical results to `sun::horizontal`; see the
[Cookbook](Cookbook#many-observers-at-one-instant).
