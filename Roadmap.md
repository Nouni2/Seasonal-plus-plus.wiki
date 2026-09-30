The plan for Spp after 1.0.0, from the [Audit](Audit) (revision 2). Each phase is a
[milestone](http://gitea.nas/nouni/Seasonal-plus-plus/milestones); each item is an [issue](http://gitea.nas/nouni/Seasonal-plus-plus/issues). Open defects are summarized in
[Known issues](Known-Issues).

| Phase | Version | Theme |
|---|---|---|
| 0 | 1.0.1 | Correctness: sunrise/sunset definition, ΔT table, input safety, validation |
| 1 | 1.1 | Free speed: bit-identical optimizations |
| 2 | 1.2 | Sub-0.1 µs per position (optional) |
| 3 | 1.3 | Faster events solver, batch API, CTest |

## Phase 0 — 1.0.1 "Correctness" (no numerical-model change)

| Item | Acceptance criterion |
|---|---|
| **BUG-09: solve sunrise/sunset for apparent upper limb = 0** | At every computed rise/set, the refracted geometric altitude of the upper limb (center + s) is 0 within 1e-5″; the §13.1 table is re-measured against the correct condition; README examples and figures regenerated; changelog entry marked prominently |
| BUG-02: correct the ΔT table (USNO, 4 decimals), **after checking the raw `deltat.data`** | Estimated DUT1 within 0.02 s of IERS on the 1st of every month, 2005–2026 |
| BUG-01: normalize `Instant` in `earth_state` | `frac ∈ [−100, 100]` gives identical results to the normalized split |
| BUG-03: polar-night guard | Dense scan (§3) reports 0 inconsistencies at \|φ\| ≤ 90° |
| BUG-04: fix `norm360` / 2π wraps (cheap, S4) | Results ∈ [0, 360) for all inputs, including −0.0 and −tiny |
| BUG-05: validation + finite checks | Invalid dates rejected (or documented); no UB under UBSan with NaN |
| BUG-06/07/08, CLM-01…10: README and comment corrections | Every number in the README reproducible from a repo tool |
| TST-01 (b), correctness: event-definition specification + independent references (SOFA/ERFA positions; almanac rise/set with the definition checked) | Every event condition written down and checked against the code; positions agree with SOFA/ERFA within the documented model differences; rise/set offsets from the almanac explained by the documented definition |
| TST-01 (a), fidelity: extended-precision reference of the whole pipeline | Reports max, RMS and bias for RA, Dec, alt, az and event instants over 1000 BC–3000 AD |

## Phase 1 — 1.1 "Free speed" (bit-identical)

| Item | Target |
|---|---|
| PERF-01 observer hoisting | `altitude_deg` ≤ 340 ns |
| PERF-05 single TLS access / context object | −12 ns |
| PERF-06 exact branch reductions, per-day GMST part | −25 ns |
| PERF-07 `-fno-math-errno`, IPO, default Release, `SPP_ARCH` option | −10–20 ns |
| PERF-09 DCT table, prefill hook, documented cold cost | Headline states warm and cold |
| TST-03 bench overhaul | Per-stage, warm/cold, min-of-N, machine ID |
| **Exit criterion** | **≤ 280 ns warm (estimate), bit-identical outputs to 1.0.1 on the golden set** |

## Phase 2 — 1.2 "Sub-0.1 µs" (optional; rounding-order changes, gated by TST-01)

No known use case requires this phase (see §0). Schedule it after Phase 3's PERF-08 if batch throughput is the priority.

| Item | Target |
|---|---|
| PERF-03 fit the apparent vector + EoE (+ Δψ, Δε for the public API) | Removes ~80 ns |
| PERF-02 vector observer pipeline | Removes ~110 ns |
| PERF-04 Clenshaw reassociation + 8-lane AVX2 layout; evaluate 8-day/deg-16 | Clenshaw ≤ 25 ns |
| **Exit criterion** | **< 100 ns warm single position (target 70 ns); §6.2 gate met (error no worse than 1.0.1 against the reference); cache_check PASS on all quantities** |

## Phase 3 — 1.3 "Events and batch"

| Item | Target |
|---|---|
| PERF-08 safeguarded Newton, conditional classification | ≤ 10 evaluations/day; `events::day` ≤ 1.2 µs |
| PERF-10 batch API | ≤ 50 ns/position in batches of ≥ 64 |
| TST-04 CTest | cache_check + golden + invariants in CI |
