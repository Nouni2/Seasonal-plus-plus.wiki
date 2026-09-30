How the engine is put together: its layers, what happens during one call, the ephemeris cache, and
the design decisions behind them.

## Layers

```
            ┌──────────────────────────────────────────────┐
  events    │ transit · crossing · day                     │  root-finding over time
            ├───────────────┬──────────────┬───────────────┤
  objects   │ sun           │ earth        │ sky           │  what most code calls
            ├───────────────┴──────────────┴───────────────┤
  model     │ vsop87d · iau1980 · laskar · meeus ·         │  one namespace per theory
            │ espenak_meeus · saemundsson                  │
            ├──────────────────────────────────────────────┤
  core      │ Time · Instant · calendar · types · angles   │  vocabulary
            └──────────────────────────────────────────────┘
  internal: detail::earth_state (ephemeris cache), generated VSOP87D tables
```

Each layer only calls the layers below it. Every stage is a public function, so any intermediate
quantity can be computed on its own.

## Source map

| Path | Responsibility |
|---|---|
| `include/spp/core/time.hpp`, `src/core/time.cpp` | `Instant`, `Time`, time scales, leap-second table, DUT1 estimate |
| `include/spp/core/calendar.hpp`, `src/core/calendar.cpp` | Civil dates, Julian/Gregorian switch |
| `include/spp/core/types.hpp` | `Ecliptic`, `Equatorial`, `Horizontal`, `Observer`, `Atmosphere` |
| `include/spp/core/angles.hpp`, `constants.hpp` | `norm360`, `wrap180`; physical and time constants |
| `include/spp/sun.hpp`, `src/sun.cpp` | Geometric and apparent Sun, semidiameter, `horizontal` |
| `include/spp/earth.hpp`, `src/earth.cpp` | Nutation, obliquity, ΔT, sidereal time |
| `include/spp/sky.hpp`, `src/sky.cpp` | Frame transforms, parallax, diurnal aberration, refraction |
| `include/spp/events.hpp`, `src/events.cpp` | Transit, crossings, `day` |
| `src/earth_state.hpp`, `src/earth_state.cpp` | The Chebyshev ephemeris cache (internal) |
| `include/spp/model/*`, `src/model/*` | The theories, one pair of files per theory |
| `src/model/iau1980_terms.hpp` | The 106 nutation terms (internal) |
| `data/VSOP87D.ear` | VSOP87D Earth series, source data |
| `tools/vsop_gen.cpp` | Turns the data file into C++ tables at build time |

## One call, step by step

What `sun::horizontal(t, observer)` does:

| Step | Function | Computes |
|---|---|---|
| 1 | `t.tt()` | TT = UTC + (TT − UTC), from the leap-second table (or ΔT) |
| 2 | `earth::nutation(tt)` | Δψ, Δε from the cache; ε₀ from Laskar; ε = ε₀ + Δε |
| 3 | `sun::apparent(tt, n)` | L, B, R from the cache (same instant: served from the memo) → λ = L + 180°, β = −B → FK5 → + Δψ − aberration → α, δ |
| 4 | `t.ut1()`, `earth::lst_deg` | UT1 = UTC + DUT1 → GMST → + Δψ cos ε + longitude → local sidereal time |
| 5 | `sky::observe` | Parallax → diurnal aberration → altitude and azimuth → refraction at the observer's pressure |

Steps 1–4 depend only on the instant; step 5 is the only per-observer work. Nutation is computed once
(step 2) and used by both the apparent place (step 3) and sidereal time (step 4), so they always agree.

## The ephemeris cache

Evaluating VSOP87D (2,425 cosines) and the nutation series (106 terms) directly costs tens of
microseconds. Both are smooth over days, so the engine serves them from Chebyshev fits:

| Property | Value |
|---|---|
| Quantities | L, B, R (VSOP87D Earth), Δψ, Δε (IAU 1980) |
| Segment | 16 days, aligned on J2000.0 |
| Fit | Degree 24 per quantity, from 25 direct evaluations at the Chebyshev nodes |
| Offset | Each quantity is fitted relative to its value at the middle node |
| Storage | 64 segments, direct-mapped (segment k in slot k mod 64): about 2.8 years without eviction |
| Size | 1,048 bytes per segment, 67 KB per thread |
| Scope | `thread_local`: every thread has its own cache, so there is no locking |
| Memo | The last instant's result is kept, because each position asks for the same instant twice (steps 2 and 3) |

A segment is built the first time an instant in it is needed (about 0.5 ms). After that, an instant
costs one Clenshaw evaluation. The fit is as accurate as the direct double-precision evaluation it
replaces; `spp_cache_check` verifies this (see [Validation tools](Validation-Tools)).

Full description: [Numerical methods](Numerical-Methods#chebyshev-earth-state).

## Build-time data

The VSOP87D coefficients are not read at run time. During the build, `vsop_gen` parses
`data/VSOP87D.ear` with `std::from_chars` (correctly rounded) and writes the coefficients as hex-float
literals into a generated header, which the compiler reads back bit for bit. The library has no data
files and no dependencies at run time.

## Time handling

- **Split Julian Dates.** Every instant is an integer day plus a fraction, so the fraction keeps about
  10 ps of resolution at any date. A single `double` Julian Date would resolve only ~20 µs today.
- **Distinct scales.** `Instant<UTC>`, `Instant<UT1>` and `Instant<TT>` are different types: using the
  wrong scale does not compile.
- **One `Time` object.** A `Time` holds UTC and its DUT1, and derives UT1 and TT on demand, so one
  instant always yields consistent values on every scale.

## Event solving

- **Transit:** Newton steps on the hour angle with the fixed slope 360°/day.
- **Crossings:** an analytic first guess from the hour-angle equation, a bracket found by walking
  outward in doubling steps, then Illinois (modified regula falsi) to 1 µs.
- **A day:** transit, day-type classification, then two crossings: about 22 full evaluations.

Details: [Events](Events). Planned improvement (fewer evaluations): [Roadmap](Roadmap).

## Design principles

1. **Precision first.** No fast-math, no floating-point contraction; every shortcut is checked against
   extended precision. See [Building](Building#floating-point-policy).
2. **Explicit models.** Every number comes from a named theory in `spp::model`, so which model produced
   it is always clear.
3. **No dependencies.** Only the C++ standard library.
4. **The library is the engine.** The `spp` executable is a thin front end; everything is available
   through the API.
