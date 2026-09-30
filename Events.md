## 13.1 Definitions

> **Known issue (BUG-09, S1).** The sunrise/sunset condition below does not make the upper limb touch the horizon: at the computed instant the upper limb is still ~2.75′ below it by Spp's own refraction model. The table "Relation to the almanac convention" measures against −0.8333°, not against the correct upper-limb condition (center at a geometric altitude of about −0.8405° with the default atmosphere at sea level). Workaround: [Known issues](Known-Issues).

| Event | Condition on the Sun's center |
|---|---|
| Sunrise, sunset | Apparent (refracted, topocentric) altitude = −(959.63″/R) |
| Civil twilight | Apparent altitude = −6° |
| Nautical twilight | Apparent altitude = −12° |
| Astronomical twilight | Apparent altitude = −18° |
| Any event | Apparent altitude = any target, via `events::crossing` |
| Transit | Hour angle of the apparent Sun = 0 |

- **959.63″/R** is the Sun's apparent semidiameter at distance R (AU), so the
  event is the upper limb touching the horizon. It varies from 15.73′ in July
  to 16.27′ in January; `events::day` takes it at transit
  (`sun::semidiameter_deg`). The constant `events::upper_limb_deg` (−16′) is
  its mean, for use with `events::crossing`.
- **Twilights** lie at −4° and lower, where no refraction is applied
  ([§12](Observer-Corrections#12-atmospheric-refraction)), so they are geometric altitudes.
- **Transit** uses the geocentric hour angle. Parallax does not move it, and
  diurnal aberration moves the topocentric transit by at most about 0.023 s
  ([§10](Observer-Corrections)).

**Relation to the almanac convention.** Almanacs define sunrise and sunset
as the geometric altitude of the center at −0.8333°: the 34′ of refraction at
the horizon plus the 16′ semidiameter, both taken as fixed. Spp instead
refracts the center itself, which sits a semidiameter below the horizon, where
the refraction is larger. With the default atmosphere and a 16′ semidiameter,
its condition corresponds to a geometric altitude of −0.8956° (37.74′ of
refraction). So Spp's sunrise comes earlier and its sunset later than the
almanac convention, symmetrically (measured, sea level, 2026, with the actual
semidiameter):

| Place and date | Sunrise | Sunset |
|---|---|---|
| Equator, March equinox | −15.2 s | +15.2 s |
| 48.86° N (Paris), June solstice | −26.6 s | +26.6 s |
| 48.86° N (Paris), December solstice | −30.4 s | +30.4 s |
| 60° N, June solstice | −48.0 s | +48.0 s |

The difference grows with latitude because the Sun crosses the horizon at a
shallower angle. To reproduce the almanac convention exactly, solve for the
geometric altitude −0.8333° with refraction disabled:
`events::crossing(transit, obs, {.refraction = false}, -50.0 / 60.0, dir)`.

## 13.2 One day

`events::day(date, obs, atm, dut1)`:

1. **First guess.** Local solar noon is taken as 12:00 − λ<sub>obs</sub>/15 h
   UTC on the given date, split into whole hours, minutes and seconds.
2. **Transit** is refined from it ([§13.3](#133-transit)).
3. **Target.** The limb altitude is −s, with s = 959.63″/R at transit.
4. **Classification.** h<sub>noon</sub> is the apparent altitude at transit,
   and h<sub>before</sub>, h<sub>after</sub> the apparent altitudes 12 h
   before and after it, approximating the two lower culminations.
   - h<sub>noon</sub> < −s: `PolarNight`, duration 0 h.
   - h<sub>before</sub> > −s and h<sub>after</sub> > −s: `PolarDay`,
     duration 24 h.
   - Otherwise `Normal`.

> **Known issue (BUG-03).** At exactly ±90° latitude near the equinoxes, a day can be classified `PolarNight` although the Sun is above the limb at the start or end of the window: the transit altitude is not the daily maximum there. See [Known issues](Known-Issues).
5. **Rise and set** are the crossings of −s before and after transit
   ([§13.4](#134-crossings)).
6. **Duration** is the time above the horizon within the 24 h centered on
   transit: set − rise, in hours, computed from the split JDs. Rise and set
   may fall on the UTC dates on either side of `date`.

**Days next to polar day.** On the last day before polar day, the Sun rises
but does not set again within 12 h of transit; on the first day after it, the
Sun sets but was already up 12 h before transit. Such a day is `Normal` with
only one of `rise` and `set`, and the missing end of the window counts as
daylight. For example, at 70° N on 2026-07-27 the Sun sets at 23:44:30 UTC
with no sunrise, and the duration is 23.63 h.

## 13.3 Transit

The hour angle of the Sun advances at

$$
\frac{dH}{dt} = 360.9856^\circ/\text{day} - \frac{d\alpha}{dt} \approx 360^\circ/\text{day},
$$

since α increases by about 1° per day (0.9°–1.1° over the year); over 2026
the rate stays between 359.876° and 360.089° per day. Newton's method with
the fixed slope 360°/day,

$$
t \leftarrow t - \frac{H(t)}{360}\ \text{days},
$$

shrinks the error by a factor of about 3,000 or more per step, because the
slope is off by at most 0.035 %. The iteration stops when |H| < 10⁻⁹°
(≈ 0.2 µs of time), or when a step no longer reduces |H|, which is the
rounding noise floor, or after `max_iter` steps. From the first guess (off by
up to about 16 minutes, the equation of time) it typically converges in 3 or 4
steps.

## 13.4 Crossings

`events::crossing` finds when the apparent altitude reaches a target
h<sub>t</sub> on one side of transit. With f(t) = h(t) − h<sub>t</sub>,
f ≥ 0 at transit is required; otherwise there is no crossing and the result
is empty.

**1. Analytic first guess.** From the altitude equation of
[§11](Observer-Corrections#11-horizontal-coordinates), the hour angle at which a body of
declination δ reaches altitude h₀ satisfies

$$
\cos H_0 = \frac{\sin h_0 - \sin\varphi\sin\delta}{\cos\varphi\cos\delta}.
$$

Here δ is the Sun's declination at transit, and the target is converted to a
geometric altitude by h₀ = h<sub>t</sub> − r, where r = refraction(h<sub>t</sub>)
− h<sub>t</sub> estimates the refraction at the event. If |cos H₀| < 1, the
guess is t<sub>transit</sub> ± H₀/360 days, with H₀ in degrees: minus before
transit, plus after.

**2. Bracket.** f is evaluated at the guess.

- If f ≥ 0 (not yet past the crossing), the search steps away from transit by
  2 minutes, doubling the step each time, until f < 0. It stops if it would go
  more than half a day from transit.
- If f < 0 (already past), it steps back toward transit the same way until
  f ≥ 0, and uses transit itself if it gets there, since f ≥ 0 is known there.

The guess is usually within a few minutes, so this takes one or two
evaluations.

**3. Fallback.** When there is no usable guess (|cos H₀| ≥ 1, near the polar
limits) or the walk fails, the bracket is found by scanning outward from
transit in 1-hour steps, up to 12 hours.

**4. Refinement.** The Illinois method (a modified regula falsi) keeps a
bracket [a, b] with f(a) ≥ 0 > f(b):

$$
x = \frac{a\,f(b) - b\,f(a)}{f(b) - f(a)} .
$$

x replaces the endpoint with the same sign of f. When the same endpoint is
replaced twice in a row, the function value stored at the other endpoint is
halved. This prevents the one-sided stagnation of plain regula falsi and gives
superlinear convergence (order about 1.44) while always keeping the root
bracketed. If x falls outside the bracket, the midpoint is used instead. The
iteration stops when the bracket is narrower than
`SolverConfig::time_tolerance_s` (default 1 µs) or after `max_iter`
iterations, and returns the bracket's midpoint.

Measured on random dates and observers, the refined instants satisfy the event
condition to better than 10⁻⁵″ in altitude. Because the apparent altitude is
continuous in time (§12), this holds for any target altitude.
