## Error budget

| Source | Size | Affects |
|---|---|---|
| VSOP87D theory (complete series) | About 1″ over several thousand years around J2000 (authors' estimate) | Solar longitude, latitude, distance |
| Nutation: the IAU 1980 theory itself (full 106-term series) | A few hundredths of an arcsecond against modern nutation (IAU 2000A) | Apparent place, sidereal time |
| Aberration: none in latitude, no barycentric motion of the Sun | Below 0.01″ | Apparent place |
| Equation of the equinoxes without the 1994 terms | Below 0.003″ | Sidereal time |
| Polar motion, not applied | Up to about 0.5″ (15 m) in the observer's coordinates; about 0.03 s in rotation | Hour angle, altitude, event times |
| TT, 1972 to 2027-06-28 | Exact (leap seconds, §2.5) | Solar position |
| TT outside that span: ΔT model | Seconds (recent past, near future) to hours (antiquity) → 0.041″ per second | Solar position |
| ΔT prediction after 2026 ([§2.6](Time-and-Delta-T#26-δt)) | Unknown and growing with time | Solar position; estimated DUT1 |
| Estimated DUT1, 1972 to 2027 ([§2.5](Time-and-Delta-T#25-time-scales)) | Typically a few hundredths of a second (0.03 s at 2000.0) → under 1″ | Hour angle, altitude, azimuth, event times |
| DUT1 = 0 before 1972 | UTC is taken as UT1 | Hour angle, altitude, azimuth, event times |
| Sunrise/sunset definition vs the almanac convention ([§13.1](Events#131-definitions)) | Sunrise 15–48 s earlier (sunset later) at 0°–60° latitude | Rise/set |
| Real atmosphere vs model | Often minutes near the horizon | Rise/set, low altitudes |
| Numerical error | See below | Everything |

> **Known issues affecting this budget.** The sunrise/sunset definition row understates the real issue: the condition as implemented is biased by ~13–43 s against the upper-limb definition (BUG-09). The estimated-DUT1 row does not hold from mid-2022 to early 2026, where the ΔT table error gives up to 0.075 s (BUG-02). See [Known issues](Known-Issues).

## Numerical error

Numerical error is far below the model error:

- **Cache.** Against an extended-precision (80-bit) evaluation of the same
  series over 1000 BC–3000 AD, both the cache and direct double evaluation are
  within:

  | Quantity | Direct (double) | Cached |
  |---|---|---|
  | L | 1.2e-5″ | 1.2e-5″ |
  | B | 3.3e-11″ | 3.3e-11″ |
  | R | 1.1e-13 AU | 9.0e-14 AU |
  | Δψ | 1.8e-10″ | 2.0e-10″ |
  | Δε | 8.4e-11″ | 8.2e-11″ |

  The remaining error of both is the rounding of phases B + C·t, which reach
  about 10⁶ rad at the ends of the range. The larger figure for L reflects
  that |L| itself reaches 1.9 × 10⁴ rad (at 1000 BC).
- **GMST** is within 1.9e-7″ of the formula evaluated in exact rational
  arithmetic ([§9](Sidereal-Time)).
- **Events.** Transits converge to below 10⁻⁹° of hour angle (~0.2 µs). Rise,
  set and twilight instants converge to 1 µs, and their altitude residuals are
  below 10⁻⁵″.
