Measured with `spp_bench` on one thread: AMD Ryzen 7 7840HS, Windows 11 x86-64,
GCC 15.2.0, `release` CMake preset. Each measurement runs once before it is
timed, so all of them see the ephemeris cache already filled for the instants
they use:

| Operation | Time |
|---|---|
| `sun::apparent` | 0.18 µs |
| `events::altitude_deg` (includes the apparent Sun) | 0.48 µs |
| `events::day` (transit, rise, set) | 7.76 µs |
| `spp year` (365 days, including process start-up) | ~60 ms |

Filling one 16-day cache segment costs 25 direct series evaluations, about
0.48 ms (see below). [Numerical methods](Numerical-Methods) describes the
rest of the pipeline.

## Warm and cold cache

The figures above assume the ephemeris cache already holds the instants being computed, which is the
case for temporally coherent work (consecutive days, a year of events). An instant far from any
cached one first builds a 16-day segment from the direct series. On the machine above, `spp_bench`
measures **0.48 ms** per `events::altitude_deg` call at random instants in 1000 BC–3000 AD, about
1,000× the warm cost, and **0.52 ms** per `events::day` at random dates. One cold position takes
under a thirtieth of a 16.7 ms display frame.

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

The observer stage is the largest cost, 220 of 420 ns. The improvement plan is in the
[Roadmap](Roadmap).
