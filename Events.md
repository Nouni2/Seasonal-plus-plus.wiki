## 13.1 Definitions

| Event | Condition |
|---|---|
| Sunrise, sunset | Apparent (refracted, topocentric) altitude of the upper limb = 0° |
| Civil twilight | Apparent altitude of the Sun's center = −6° |
| Nautical twilight | Apparent altitude of the Sun's center = −12° |
| Astronomical twilight | Apparent altitude of the Sun's center = −18° |
| Arbitrary center crossing | Apparent altitude of the Sun's center = target, via `events::crossing` |
| Arbitrary limb crossing | Apparent altitude of the upper limb = target, via `events::upper_limb_crossing` |
| Transit | Geocentric hour angle of the apparent Sun = 0 |

- **Upper limb condition**: The upper limb is placed at $h_{\text{geom}} + s$, where $s = 959.63'' / R$ is the topocentric angular semidiameter at distance $R$ (AU). This position is refracted directly. The horizon crossing occurs when this refracted altitude equals 0°.
- **Twilights**: Evaluated at −6°, −12°, and −18°. Refraction fades to zero below −4° ([§12](Observer-Corrections#12-atmospheric-refraction)), so twilight targets are pure geometric altitudes.
- **Transit**: Evaluated at geocentric hour angle zero. Topocentric diurnal aberration shifts the transit instant by at most 0.023 s ([§10](Observer-Corrections#10-diurnal-aberration)).

### Relation to the almanac convention

The standard almanac convention (USNO / HMNAO) defines sunrise and sunset as the geometric center reaching a fixed altitude of −50′ (−0.8333°): a fixed 34′ horizon refraction plus a fixed 16′ semidiameter.

Seasonal++ instead computes topocentric coordinates with the exact instantaneous semidiameter ($s = 15.73'$ in July to $16.27'$ in January) and evaluates physical atmospheric refraction scaled by local temperature and pressure directly at the upper limb.

Because the physical atmosphere and topocentric geometry differ from the fixed −50′ rule, Seasonal++ results differ slightly from the almanac convention:

| Location and date | Almanac (−50′ fixed) | Spp 1.0.1 (physical limb) | Difference |
|---|---|---|---|
| Equator, March equinox | 06:00:00 UTC | 05:59:58 UTC | −2.1 s |
| Paris (48.86° N), June solstice | 03:46:57 UTC | 03:46:32 UTC | −25.0 s |
| Paris (48.86° N), December solstice | 07:41:10 UTC | 07:41:14 UTC | +4.0 s |
| 60° N, June solstice | 02:35:12 UTC | 02:34:31 UTC | −41.0 s |

To reproduce the almanac convention exactly, disable refraction and query the geometric altitude −50′:

```cpp
const spp::Atmosphere none{.refraction = false};
auto rise = spp::events::crossing(day.transit, obs, none, -50.0 / 60.0, spp::events::Direction::Before);
auto set  = spp::events::crossing(day.transit, obs, none, -50.0 / 60.0, spp::events::Direction::After);
```

---

## 13.2 One day

`events::day(date, obs, atm, dut1)` evaluates the complete solar cycle for a civil date:

1. **Initial transit guess**: Local solar noon approximated as $12:00 - \lambda_{\text{obs}}/15\text{ h}$ UTC.
2. **Transit refinement**: Refined to < 10⁻⁹° hour angle via Newton-Raphson iteration ([§13.3](#133-transit)).
3. **Horizon state**: Altitudes of the upper limb evaluated at transit ($h_{\text{transit}}$) and 12 hours before and after ($h_{\text{before}}$, $h_{\text{after}}$).
4. **Classification**:
   - $h_{\text{transit}} < 0^\circ$: `DayType::PolarNight` (duration = 0 h).
   - $h_{\text{before}} > 0^\circ$ and $h_{\text{after}} > 0^\circ$: `DayType::PolarDay` (duration = 24 h).
   - Otherwise: `DayType::Normal`.
5. **Rise and set**: Computed with `upper_limb_crossing(transit, obs, atm, 0.0, dir)`.
6. **Duration**: Daylight hours within the 24-hour window centered on transit.

### Boundary days near polar day/night

Near the polar circles, transition days occur where the Sun rises but does not set within 12 hours of transit, or sets without having risen in that window. Seasonal++ classifies these as `DayType::Normal` with the missing event stored as `std::nullopt`. Daylight duration counts from or to the boundary of the 24-hour transit window.

---

## 13.3 Transit

The Sun's right ascension advances by ~1° per day, so the geocentric hour angle rate is:

$$
\frac{dH}{dt} = 360.9856^\circ/\text{day} - \frac{d\alpha}{dt} \approx 360^\circ/\text{day}
$$

Across the year, $dH/dt$ remains between 359.876°/day and 360.089°/day. Newton's method with a fixed nominal derivative of 360°/day:

$$
t \leftarrow t - \frac{H(t)}{360}\ \text{days}
$$

contracts the error by over 3,000× per step. The solver terminates when $|H| < 10^{-9\circ}$ (~0.2 µs), when floating-point steps stagnate, or when iteration reaches `SolverConfig::max_iterations`. Most dates converge in 3 to 4 iterations.

---

## 13.4 Crossings

`events::crossing` (for the solar center) and `events::upper_limb_crossing` (for the upper limb) solve for target altitude crossings:

1. **Analytical estimate**: Evaluated from the spherical law of cosines:
   $$
   \cos H_0 = \frac{\sin h_0 - \sin\varphi\sin\delta}{\cos\varphi\cos\delta}
   $$
   where $\delta$ is declination at transit, and $h_0$ is the target altitude corrected for estimated refraction.
2. **Bracketing**: Steps away from transit in doubling steps until the sign of $h(t) - h_{\text{target}}$ changes. If the analytical guess is unavailable (near polar limits), it scans outward in 1-hour increments up to 12 hours.
3. **Root refinement**: The Illinois variant of regula falsi refines the bracket $[a, b]$:
   $$
   x = \frac{a\,f(b) - b\,f(a)}{f(b) - f(a)}
   $$
   When the same endpoint is updated consecutively, the opposing function value is halved to ensure superlinear convergence (~order 1.44) without bracket stagnation.
4. **Termination**: Stops when the time window shrinks below `SolverConfig::time_tolerance_s` (default: 1 µs). Residual altitude error is below $10^{-5\prime\prime}$.
