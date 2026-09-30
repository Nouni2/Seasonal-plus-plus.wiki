Open defects in Spp 1.0.0, from the [Audit](Audit) (revision 2, 2026-09-30). Each is scheduled in
the [Roadmap](Roadmap) and tracked in the repository's [issues](http://gitea.nas/nouni/Seasonal-plus-plus/issues).

## Wrong results

| ID | Severity | Problem | Affects | Workaround |
|---|---|---|---|---|
| BUG-09 | S1 | Sunrise/sunset refract the Sun's center, not the upper limb. At the computed instant the upper limb is ~2.75′ below the horizon by Spp's own refraction model: sunrise ~13–43 s early, sunset as much late (0°–60° latitude); day length too long by twice that. | `events::day`, `events::upper_limb_deg`, every rise/set time | For the standard atmosphere at sea level, solve for the geometric center altitude −(34.43′ + s) with refraction off: `events::crossing(day.transit, obs, {.refraction = false}, -(34.43 / 60.0) - sun::semidiameter_deg(day.transit.tt()), dir)`. This is approximate: 34.43′ is the horizon refraction at 1010 mbar / 10 °C. |
| BUG-02 | S2 | Observed ΔT for 2023–2025 is low by up to 0.075 s, so the estimated DUT1 is off by up to 0.075 s (1.1″ of hour angle) from mid-2022 to early 2026. TT is unaffected. | Hour angle, altitude, azimuth, event times in that period when DUT1 is not supplied | Pass the IERS DUT1 (Bulletin A) explicitly. |
| BUG-01 | S2 | An `Instant<Scale>` with `frac` outside [0, 1) is not rejected; the ephemeris cache extrapolates, with errors up to 218°. | Any hand-built `Instant` passed to `sun::` or `earth::` | Build instants through `Time`, or keep `frac` in [0, 1). |
| BUG-03 | S3 | At exactly ±90° latitude near the equinoxes, a day can be classified `PolarNight` while the Sun is above the limb at one end of the window. | `events::day` at the poles | Check the altitude at `transit ± 12 h` yourself. |
| BUG-05 | S3 | Invalid civil dates are accepted silently (Feb 30 → Mar 2, month 13 → next year, 1582-10-05…14 read as Julian); a NaN fraction reaches undefined behaviour. | `Time::from_utc`, `from_civil`, `from_jd` | Validate inputs before calling. |
| BUG-04 | S4 | `norm360`, `to_equatorial` and `to_horizontal` can return exactly 360° for inputs a hair below 0. | Code that relies on [0, 360) | Map 360 to 0. |
| BUG-06 | S4 | Negative years print as `-100` rather than ISO 8601 `-0100`. | `Time::iso_utc`, `spp year` | — |
| BUG-07 | S4 | TT − UTC steps by 0.5 ms at 2027-06-28 (held DUT1 taken 1.5 days early). | Instants across 2027-06-28 | Negligible (2e-5″). |
| BUG-08 | S4 | ΔT model pieces are not continuous (jumps up to 0.25 s at 1600). | Pre-1972 TT | Negligible (≤ 0.01″). |

## Documentation inaccuracies

- The headline speed (~0.4 µs per position) holds with a warm cache; a random date costs ~0.46 ms (see [Performance](Performance)).
- "Results do not depend on the target CPU" covers compiler arithmetic only; the platform math library can differ across platforms (see [Building](Building#floating-point-policy)).
- "All functions are reentrant": they are thread-safe (per-thread cache), not reentrant in the strict sense.
- The error-budget line on aberration names the Sun's barycentric motion; the term actually missing is the Earth's motion about the Earth–Moon barycenter (~0.0085″). The < 0.01″ bound holds.
- Small figure differences: TT − UTC at 1972-01-01 steps from 42.2505 s (jump 0.0665 s), not 42.249 s (0.065 s).
- Several claims have no reproducing tool in the repository (event altitude residuals, 32-day segment error, the almanac offset table, the hour-angle rate).
