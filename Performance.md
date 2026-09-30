Measured with `spp_bench` on one core (release build). Each measurement runs
once before it is timed, so all of them see the ephemeris cache already
filled for the instants they use:

| Operation | Time |
|---|---|
| `sun::apparent` | 0.17 µs |
| `events::altitude_deg` (includes the apparent Sun) | 0.43 µs |
| `events::day` (transit, rise, set) | 7.5 µs |
| `spp year` (365 days, including process start-up) | ~60 ms |

Filling one 16-day cache segment costs 25 direct series evaluations, about
0.3 ms. How the rest is achieved is described in
[Numerical methods](Numerical-Methods).

## Warm and cold cache

The figures above assume the ephemeris cache already holds the instants being computed, which is the
case for temporally coherent work (consecutive days, a year of events). An instant far from any
cached one first builds a 16-day segment from the direct series: about **0.46 ms** for a random date
in 1000 BC–3000 AD on the audit machine, roughly 1,000× the warm cost. Even then, one position fits
well inside a 16.7 ms display frame.

## Where the time goes

Measured warm, per `events::altitude_deg` call (AMD Ryzen 7 7840HS, GCC 15.2, release preset):

| Stage | ns |
|---|---|
| Time scales (`tt()`, `ut1()`) | 7 |
| Chebyshev evaluation of the earth state | 66 |
| Apparent place (FK5, aberration, ecliptic → equatorial) | ~80 |
| Local sidereal time | 20 |
| Observer stage (`sky::observe`: parallax, diurnal aberration, horizontal, refraction) | 220 |
| **Total** | **420** |

The observer stage, not the ephemeris, is the largest cost. The improvement plan is in the
[Roadmap](Roadmap); the full analysis is in the [Audit](Audit#5-performance-analysis).
