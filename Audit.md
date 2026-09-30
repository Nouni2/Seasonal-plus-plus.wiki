# Spp 1.0.0 — Technical Audit, Bug Report and Performance Roadmap

| | |
|---|---|
| **Subject** | Spp (Seasonal++) 1.0.0, commit `76ba0bc` |
| **Date** | 2026-09-30 |
| **Scope** | Library (`include/`, `src/`), build (`CMakeLists.txt`, `cmake/`), tools (`tools/`), CLI (`apps/spp`), and every quantitative claim in `README.md` |
| **Out of scope** | New features (Moon, planets, new theories, new frames). The audit judges the existing scope only. |
| **Revision** | 2 (2026-09-30). Revised after an external review of revision 1: adds BUG-09 (S1, sunrise/sunset condition), rewrites TST-01, and corrects or withdraws several revision-1 statements. The changes are listed in Appendix B. |
| **Method** | Full read of every source file. Static reasoning. Most quantitative claims were re-measured with throwaway probes, built in a scratch directory and linked against `build/release/libspp.a`; evaluation counts were taken with link-time symbol wrapping (`-Wl,--wrap`). Claims that were **not** re-measured are marked as such. One external reference was used: the USNO ΔT series. **No repository file other than this report was modified.** |
| **Test machine** | AMD Ryzen 7 7840HS (Zen 4), Windows 11, GCC 15.2.0 (MSYS2 UCRT64), `release` preset (`-O3`, baseline x86-64, no `-march`) |
| **Performance goal under review** | < 0.1 µs per topocentric solar position, with no loss of precision |

---

## 0. Executive summary

Spp 1.0.0 is a well-structured, carefully written library. Its numerical core is sound: the Chebyshev cache really is as accurate as direct double evaluation (re-measured, PASS), the split-precision GMST really is accurate to 1.9e-7″ (re-measured against exact rational arithmetic), and every CLI example in the README reproduces character for character.

The audit nevertheless found **defects that a "precision first" 1.0.0 should not ship with**:

| ID | Sev. | One-line summary |
|---|---|---|
| BUG-09 | **S1** | Sunrise and sunset do not satisfy their own definition: at the computed instant the upper limb is still **2.75′ below the horizon** by Spp's refraction model, so sunrise is systematically **~13–43 s early** and sunset as much late at 0°–60° latitude |
| BUG-01 | **S2** | A public `Instant<TT>` whose `frac` is outside [0, 1) silently extrapolates the Chebyshev fit: errors up to **218°** |
| BUG-02 | **S2** | The observed ΔT table is wrong for 2023, 2024 and 2025 (by up to 0.075 s), so the estimated DUT1 is off by up to **0.075 s (1.1″ of hour angle)** from 2022 to 2026 |
| CLM-01 | **S2** | Headline "~0.4 µs per sky position" holds only with a warm cache; a random instant costs **~460 µs** (×1000) |
| CLM-02 | **S2** | "Results do not depend on the target CPU" is false across platforms: libm is not correctly rounded and differs between UCRT, glibc and Apple libm |
| TST-01 | **S2** | No independent end-to-end validation; the missing reference is also why BUG-09 went unnoticed |
| BUG-03 | S3 | Polar-night misclassification at the poles (observed only at exactly ±90°) near the equinoxes |
| BUG-05 | S3 | Invalid civil dates (Feb 30, month 13, 1582-10-05…14) and non-finite inputs are silently accepted; NaN reaches undefined behaviour |
| BUG-04, BUG-06…08, CLM-03…10 | S4 | A contract violation that is practically unreachable (`norm360` returning 360), and small factual errors in comments/README |

The sunrise/sunset bias of BUG-09 is by far the largest error in the calendar use case: 200–600 times BUG-02. It was missed in revision 1, which checked the numbers of the README's almanac-offset table but not the definition behind them.

**Performance.** The measured warm cost of a topocentric refracted position is **420 ns**. More than half of it (220 ns) is the observer stage (`sky::observe`), not the ephemeris. The pipeline makes **~46 transcendental calls, ~8 `fmod` and 2–3 `floor` per position** (counted from the code), and each one is an indirect call into the UCRT DLL. Emulated TLS adds three calls. The Chebyshev evaluation (66 ns) is latency-bound on a serial dependency chain.

**Relevance of the 0.1 µs goal.** No per-frame use needs it: even a cold random date (~0.46 ms natively) fits well inside a 16.7 ms frame, so 1.0.0 is already fast enough for interactive use. Warm throughput matters for batch work (every day of a year across a grid of latitudes). There the useful item is PERF-08 (`events::day` 7.4 µs → ~1 µs). The sub-0.1 µs single-position work below is optional and lower priority than every Phase 0 item.

**Getting below 0.1 µs is achievable without loss of precision** (projection, not measurement), but not by micro-tuning. It needs:

1. Hoisting observer invariants (bit-identical).
2. A vector (rotation-matrix) observer pipeline.
3. Fitting the apparent Sun vector directly in the cache ("fit what you use").
4. Shortening the Clenshaw critical path.
5. Removing emulated TLS and the library `floor`/`fmod` calls.

The projected single-call cost is **~65–80 ns** (an estimate built from measured unit costs). A batch API may bring throughput to **≤ 50 ns/position**. `events::day` can drop from **7.4 µs to ~1 µs** with a derivative-based solver (22 → ~10 pipeline evaluations per day). Section 6 has the roadmap.

---

## 1. Severity scale

| Level | Meaning |
|---|---|
| **S1 — Critical** | Wrong results in the documented, normal use; or a central published claim that is false |
| **S2 — Major** | Wrong results in a reachable case; a misleading headline claim; a large performance defect |
| **S3 — Minor** | Edge-case wrong results, API hazards, contract violations |
| **S4 — Note** | Imprecise documentation, hygiene, future-proofing |

IDs: `BUG-` defects, `CLM-` published claims, `PERF-` performance, `API-`, `BLD-` build, `TST-` validation/tooling.

One S1 finding was identified (BUG-09), in revision 2.

---

## 2. Toolchain facts established during the audit

| # | Fact | Evidence |
|---|---|---|
| T1 | `thread_local` in `src/earth_state.cpp` compiles to **emulated TLS**. Each `earth_state()` call makes one `__emutls_get_address` call (for `last`), and a memo miss makes a second one (for `cache`). A position calls `earth_state` twice, so it makes **3 calls**. | `nm libspp.a`: `U __emutls_get_address`, `__emutls_v.…cacheE`, `__emutls_v.…lastE`; relocations in `evaluate` and `earth_state` |
| T2 | All libm functions on the hot path (`sin`, `cos`, `tan`, `asin`, `atan`, `atan2`, `pow`, `fmod`, **and `floor`**) are **indirect calls into `api-ms-win-crt-math-l1-1-0.dll`**. `std::floor` is not inlined, because without SSE4.1 (`roundsd`) GCC emits a library call. | `objdump -d spp_bench.exe`: `<floor>: jmp *__imp_floor`, and likewise for the others |
| T3 | GCC fuses `sin(x)`/`cos(x)` pairs into `sincos`, but MinGW's `sincos` only calls `sin` and then `cos`, so the fusion saves nothing. | `objdump`: `<sincos>: call sin; call cos` |
| T4 | The UCRT math library is reported to select FMA3 code paths at run time on CPUs that have FMA3 (`_set_FMA3_enable`). If so, the two paths need not agree bit for bit. | **Not verified in this audit**: stated from recollection of the Microsoft CRT documentation. No run was made with FMA3 disabled. Check the documentation and compare outputs before relying on it. |
| T5 | The Clenshaw loop is vectorized with **SSE2 only** (2 lanes: 5 quantities = 2 + 2 + 1), because the default build targets baseline x86-64. | `objdump` of `evaluate`: `mulpd/subpd/addpd` plus scalar remainder |

---

## 3. Bug report

### BUG-09 — Sunrise and sunset do not satisfy their own definition (S1)

*Added in revision 2. The IDs of the other findings are unchanged.*

- **Location:** `src/events.cpp:210-212` and `:222-223` (target `limb = −semidiameter` passed to `crossing_impl`); `include/spp/events.hpp:13-15`; README "Conventions / Events", §13.1, §13.2
- **Claim:** *"Sunrise and sunset are the instants the upper limb touches the horizon: the apparent (refracted) altitude of the Sun's center equals minus its semidiameter."*
- **Why the two halves disagree:** The code refracts the **center** at the center's geometric altitude and asks that the result equal −s. The upper limb sits s higher, where the refraction is smaller: near the horizon, refraction changes by ~2.7′ across one solar radius. Applying the center's refraction to the limb is therefore wrong by that amount.
- **Evidence** (Spp's own Saemundsson formula, default atmosphere 1010 mbar / 10 °C, s = 16′; the same values as README §13.1):

  | Quantity at Spp's computed sunrise | Value |
  |---|---|
  | Geometric altitude of the center | −0.8956° |
  | Refraction at the center | 37.74′ |
  | Apparent altitude of the center | −16.00′ (= −s, as coded) |
  | Geometric altitude of the upper limb | −0.6289° |
  | Refraction at the upper limb | 34.99′ |
  | **Apparent altitude of the upper limb** | **−2.75′** |

  The condition the documentation states, *apparent altitude of the upper limb = 0*, puts the center at a geometric altitude of −0.5738° − 0.2667° = **−0.8405°**, since refraction is 34.43′ at an apparent altitude of 0 (README §12). Spp solves for −0.8956° instead, **0.055° lower**.
- **Impact:** A systematic bias in normal, documented use, with the same sign every day: sunrise too early, sunset too late. The README's almanac-offset table (§13.1) measures Spp against −0.8333°, not against the correct condition. Against the correct condition, the bias is ~89% of those figures:

  | Place and date (sea level, 2026) | Bias (estimate) |
  |---|---|
  | Equator, March equinox | ~13.5 s |
  | 48.86° N, June solstice | ~24 s |
  | 48.86° N, December solstice | ~27 s |
  | 60° N, June solstice | ~43 s |

  That is 200–600 times BUG-02. The error also affects `duration_hours` (about 27–86 s too long per day) and every figure in the README built from sunrise and sunset. The README does disclose the offset against the almanac, but presents it as a difference of convention while claiming a definition the code does not compute. That false central claim is what makes this S1 rather than S2. **The per-location figures are scaled from the README's table, not re-measured; Phase 0 must measure them.**
- **Recommendation:**
  1. Solve for **apparent altitude of the upper limb = 0**: f(t) = refraction(h_geo,center(t) + s) = 0, where refraction takes a geometric altitude, like `sky::refraction`. This is a different objective from `crossing`'s refracted-center target, so `events::day` needs its own objective. Keep `crossing` for arbitrary center targets (twilights).
  2. Document the definition, the residual real-atmosphere uncertainty (minutes), and the difference from the almanac's −0.8333°, which becomes ~1.7 s at the equator.
  3. Re-measure and republish the §13.1 table, and every README example and figure that shows a rise or set time.
  4. Semantic-versioning note: this changes the results of `events::day` but not its signature. Ship it as 1.0.1 with a changelog entry marked prominently.

### BUG-01 — Unnormalized `Instant<TT>` silently extrapolates the Chebyshev fit (S2)

- **Location:** `include/spp/core/time.hpp:20-31` (public aggregate `Instant`), `src/earth_state.cpp:83-91` (`evaluate`)
- **Description:** `evaluate` picks the segment from `t.day` alone and assumes `frac ∈ [0, 1)`: *"frac is in [0, 1), so the integer day alone selects the segment."* `Instant<Scale>` is a public aggregate with public fields, and `sun::geometric/apparent/semidiameter_deg` and `earth::nutation` all take one. Nothing enforces the invariant. With `frac` outside [0, 1), the local coordinate `x` leaves [−1, 1] and the degree-24 series is **extrapolated**.
- **Evidence** (same physical instant, only the split changed; `sun::apparent`):

  | `frac` | ΔRA | ΔDec |
  |---|---|---|
  | 1.40, 3.40, −0.60 | 0 | 0 (still inside the segment) |
  | 10.40 | −29,355″ (−8.2°) | +5,408″ |
  | 30.40 | −527,160″ (−146°) | −93,547″ |
  | −9.60 | −785,840″ (−218°) | +117,000″ |

- **Impact:** Silent, arbitrarily large errors for anyone who builds an `Instant` by hand, for example `Instant<TT>{jd_day, hours / 24.0}` or an offset added to `frac`. Whether the error appears depends on where the instant falls in its 16-day segment, so the bug is intermittent.
- **Recommendation:** Normalize in `detail::earth_state` (one `floor` and one add; with PERF-06 it is branch-only). Alternatively, make `Instant` a class with a normalizing constructor. The first option keeps the API and costs ~1 ns.

### BUG-02 — Observed ΔT table wrong for 2023–2025 (S2)

- **Location:** `src/model/espenak_meeus.cpp:15-21`; README §2.6 table
- **Evidence:** USNO `deltat.data` (primary series), 1 January of each year, against Spp:

  | Year | USNO | Spp | Error |
  |---|---|---|---|
  | 2022 | 69.2945 | 69.29 | −0.0045 s |
  | 2023 | 69.2039 | 69.18 | −0.024 s |
  | 2024 | 69.1752 | 69.10 | **−0.075 s** |
  | 2025 | 69.1377 | 69.07 | **−0.068 s** |
  | 2026 | 69.1099 | 69.11 | 0.00 |

  The README admits: *"the earlier values have not been re-checked against their source."*

  **Provenance caveat:** the USNO values above were obtained with a web fetch that passes the page through a summarising model, not by downloading the raw file. They are plausible and consistent with the rest of the series, but **the raw `deltat.data` must be checked before the table is edited.**
- **Impact:** From 1972 to 2027, TT is exact (leap seconds), so **TT is not affected**. The **estimated DUT1** is, because it equals (TT − UTC) − ΔT. It is wrong by up to **0.075 s** between 2022-07 and 2026-01. That is **1.1″ in hour angle, altitude and azimuth**, and 0.075 s in every event time. This contradicts the README's "typically a few hundredths of a second (under 1″)". For example, on 2024-01-01 Spp estimates DUT1 = +0.084 s, while the true value is ≈ +0.009 s.
- **Recommendation:** Replace the values with the USNO 1 January figures (2005–2026, 4 decimals). Consider quarterly or monthly sampling, since the USNO series is monthly. Add a unit check of estimated DUT1 against a few IERS Bulletin A values per year.

### BUG-03 — Polar night misclassified at the poles near the equinoxes (S3)

- **Location:** `src/events.cpp:216-220`
- **Description:** `PolarNight` is declared when the altitude **at transit** is below the limb, which assumes the transit altitude is the maximum within the ±12 h window. Very close to a pole, the diurnal altitude swing (≈ 2 cos φ cos δ) becomes smaller than the change in declination over 12 h near an equinox (~0.2°), so the maximum lies at the window edge. By that estimate, the affected band is |φ| ≳ 89.9°. At 89.75°, the swing is ~0.5°. The scan found cases **only at exactly ±90°**.
- **Evidence:** A dense scan (every 2 min over ±12 h) of 88,330 days at |φ| = 60°–90° in 0.25° steps found:
  - lat +90.00, 2026-09-25: classified `POLAR_NIGHT`, but the maximum altitude is −0.1685° while the limb target is −0.2658°. The Sun is up at the start of the window.
  - lat −90.00, 2026-09-20: the same situation.

  No other inconsistency: no `Normal` day without both events, no false `PolarDay`, and no missed astronomical dusk (2,760 cases, 55°–66°).
- **Impact:** Wrong day type and wrong 0 h duration at the poles near the equinoxes. The README's "Limitations" section acknowledges only the ±12 h sampling of lower culminations, not this.
- **Recommendation:** When the transit altitude is within `|dδ/dt|·12 h` of the limb, also evaluate the window ends before declaring polar night (2 extra evaluations, only in that band). Also document that "transit" is ill-defined at |φ| = 90°.

### BUG-04 — Angle normalizers can return exactly 360° (S4; S3 in revision 1)

- **Location:** `include/spp/core/angles.hpp:10-13`, `src/sky.cpp:31` and `:56`, `src/sky.cpp:104-105`
- **Evidence:** `norm360(-1e-20)` returns `360` (the contract is [0, 360)), because `r + 360.0` rounds up to 360. `sky::to_equatorial({-1e-20, 0, 1}, 23.4).ra_deg` also returns `360`. The same `x < 0 ? x + 2π` pattern in `to_horizontal` (azimuth) and `parallax` has the same flaw.
- **Impact:** Callers that bin or index by angle, or compare with `< 360`, get an out-of-range value. Reachable in principle, but in practice the input must land within ~1e-14° below zero: for λ at the March equinox, that is a window of a few nanoseconds of time. Only constructed inputs hit it realistically. Hence S4.
- **Recommendation:** Follow the add with `if (r >= 360.0) r = 0.0;` (and the same for 2π).

### BUG-05 — No input validation; NaN reaches undefined behaviour (S3)

- **Location:** `src/model/meeus.cpp:10-32`, `src/core/time.cpp:38-46`
- **Evidence:**
  - `from_utc(2026, 2, 30)` gives 2026-03-02.
  - `from_utc(2026, 13, 1)` gives 2027-01-01.
  - `from_utc(1582, 10, 10)` gives **1582-10-20**, because a date inside the reform gap is treated as Julian.
  - All three are silent.
  - `from_jd(d, NaN)` reaches `static_cast<std::int64_t>(std::floor(NaN))`, which is **undefined behaviour**. NaN or ±inf observer coordinates propagate silently.
- **Recommendation:** Validate in the `Time` factories, either returning `std::optional`/`expected` or asserting in debug builds. At a minimum, reject non-finite values before the integer cast. Document that hour 24 and overflowing seconds are accepted as rollover, if that is intended.

### BUG-06 — Non-ISO formatting of negative years (S4)

- **Location:** `src/core/time.cpp:171`, `apps/spp/main.cpp:159`
- **Evidence:** Year −100 prints as `-100-03-01T…` and year −5 as `-005-…`. ISO 8601 expanded representation (and the README's own input example, `-0100-03-01`) uses a sign plus at least 4 digits: `-0100`.
- **Recommendation:** Format as `{:+05d}` when the year is < 0 or > 9999.

### BUG-07 — DUT1 held after the leap-second table is not the value the comment and README describe; TT jumps 0.5 ms (S4)

- **Location:** `src/core/time.cpp:78-80`; README §2.5
- **Evidence:** The comment says *"noon of the last day covered"* and the README says *"The value on 2027-06-28, held"*. The code evaluates at JD 2461583.0, which is **2027-06-26 12:00 UTC**, 1.5 days before the boundary. Measured TT − UTC: 69.184000 s at 2027-06-27 23:59:59.999, then 69.184506 s at 2027-06-28 00:00. That is a **0.506 ms step**, contrary to *"keeps TT continuous"*.
- **Impact:** Negligible physically (2e-5″ of solar longitude). It is a false statement of fact.
- **Recommendation:** Evaluate the held DUT1 at the boundary instant itself (MJD 61584.0 − ε, in the last covered day). Otherwise, correct the comment and the README.

### BUG-08 — ΔT pieces are not continuous, contrary to a code comment (S4)

- **Location:** `src/model/espenak_meeus.cpp:96` (*"continuous at 1600, 500 and -500"*)
- **Evidence:** Measured jumps: **−0.251 s at 1600**, −0.087 s at 500, −0.024 s at −500, −0.162 s at 1700, −0.088 s at 1900, and −0.031 s at 2005 (1986–2005 polynomial against the table).
- **Impact:** ≤ 0.01″ on the solar position. It also means a small discontinuity in the objective function when a root-finder straddles a boundary. The comment is false.
- **Recommendation:** Fix the comment, or add the usual continuity offsets.

---

## 4. Audit of published claims

### 4.1 Claims found false or overstated

| ID | Sev. | Claim (location) | Finding |
|---|---|---|---|
| **CLM-01** | **S2** | "~0.4 µs per sky position" (banner line 17), "About 0.4 µs for a refracted topocentric altitude" (Features) | True **only with a warm cache and temporally coherent queries**. A random instant in 1000 BC–3000 AD measured **460.9 µs per `sun::horizontal` call**, because every call builds a fresh 16-day segment. The Performance section says "cache already filled", but the headline does not. Qualify the headline, and publish the cold cost next to it. |
| **CLM-02** | **S2** | "`-ffp-contract=off`: … results do not depend on the target CPU"; `SppFlags.cmake`: "Results must be reproducible across machines" | The flags make **compiler code generation** deterministic, not the results. Every transcendental comes from the platform libm (T2), which is not correctly rounded and differs between UCRT, glibc and Apple libm, so last-bit reproducibility **across platforms** is not guaranteed. Whether results also vary between CPUs on the same platform depends on T4, which is unverified. Reword it as "no compiler-introduced contraction or excess precision" and state the libm dependency. |
| CLM-03 | S4 | "Filling one 16-day cache segment costs … about 0.3 ms" | **Not reproduced**, which is not the same as false: a random-instant call measured ≈ 0.46 ms here, and the figure depends on the machine and boost clock. A separate direct-evaluation timing (~40 µs/call × 25 nodes ≈ 1 ms) contradicts the 0.46 ms, so the in-audit timing of the cold path is itself unreliable and needs a proper cold benchmark (TST-03). Independently, each build recomputes the 3,125 DCT cosines `cos(πj(k+½)/25)`, which are the same for every segment and every quantity (`earth_state.cpp:64`). |
| CLM-04 | S3 | "All functions are reentrant" (Thread safety) | They are **thread-safe**, through `thread_local`. They are not reentrant in the strict sense: they have hidden mutable state, and emulated TLS allocates with `malloc` on a thread's first use, which is not async-signal-safe. Say "thread-safe". |
| CLM-05 | S4 | Error budget: aberration "Below 0.01″ … no barycentric motion of the Sun" | *Revised; revision 1 double-counted.* For the Sun, the relevant velocity is the Earth's velocity **relative to the Sun**. To first order, the Sun's barycentric motion cancels between light-time and aberration, so it is not an error term. The term that really is missing is the Earth's motion about the Earth–Moon barycenter (~12.4 m/s ≈ **0.0085″**): the Keplerian −20.4898″/R formula ignores it, although VSOP87D includes the lunar wobble in the position. The README's "below 0.01″" bound holds. Only the attribution needs correcting: name the lunar term, not the Sun's barycentric motion. |
| CLM-06 | S4 | "TT − UTC steps from the model (42.249 s) to 42.184 s, a jump of 0.065 s" | Measured 42.2505 s and **0.0665 s**. |
| CLM-07 | S4 | "the direct form errs by up to 3.8 × 10⁻⁴″" (GMST) | **Not reproduced**, which is not the same as false: this audit's direct form reached 4.4e-4″ on 3,000 random instants, but the figure depends on the evaluation order used for "direct". The split form, 1.93e-7″, is **confirmed**. |
| CLM-08 | S4 | "fitting it directly would lose ~10 bits" (`earth_state.cpp:25`, README) | Plausible, but not measured. *Revised; revision 1's reasoning was wrong:* in Clenshaw, c₀ is added only at the end, so the recurrence never sees the large value. The benefit of the offset is in the **coefficient fit**: projecting samples of ~2×10⁴ rad puts ~1e-11 rad of absolute rounding error into every coefficient, instead of ~1e-17 rad. How much of that survives into the result, after the final rounding to ulp(L) ≈ 3.6e-12 rad, is what should be measured before quoting a number of bits. |
| CLM-09 | S4 | "Estimated DUT1 … typically within a few hundredths of a second" | False from 2022-07 to 2026-01 (up to 0.075 s): see BUG-02. |
| CLM-10 | S4 | Claims not reproducible from the repository: altitude residuals "below 10⁻⁵″"; "32-day segments … add error in B"; the almanac offset table (−15.2 s … −48.0 s); the "359.876°–360.089°/day" hour-angle rate; the GMST rational check | None of these has a tool in `tools/`, and this audit did not re-measure them either (except GMST, which is confirmed). The almanac table is also affected by BUG-09: its numbers may be right, but it compares against the wrong baseline. Add the others to the validation tools (see TST-01). |

### 4.2 Claims verified

| Claim | Result |
|---|---|
| All CLI examples in the README (`day` Paris, Tromsø, Sydney; `sun` equinox; `year` first rows) | **Identical output** |
| Bench: `sun::apparent` 0.17 µs, `altitude_deg` 0.43 µs, `day` 7.5 µs | 0.16–0.17 / 0.43 / 7.33–7.62 µs (3 runs) ✔ |
| Cache accuracy table (L 1.2e-5″, B 3.3e-11″, R 9.0e-14 AU, Δψ 2.0e-10″, Δε 8.2e-11″) | `spp_cache_check`: identical values, PASS ✔ |
| 2,425 VSOP87D terms and per-block counts | ✔ |
| Fastest Earth term: 7.0 days, amplitude 1e-10…1e-8 rad; terms > 1e-8 rad have periods ≥ 9.4 days | 7.006 d, A = 1.7e-9; 9.39 d ✔ |
| Chebyshev tail estimates (1e-19 rad, 1e-11″) | Consistent with J₂₅(ωh) ✔ |
| GMST split form within 1.9e-7″ of exact | 1.93e-7″ ✔ |
| Estimated DUT1: −0.176 s (2020-01-01), +0.074 s (2026-01-30), +0.324 s (2000-01-01) | −0.1758, +0.0737, +0.3245 ✔ |
| ΔT bridge: 69.77 s (2030), 77.24 s (2040); Espenak–Meeus 2025 = 74.47 s | ✔ |
| Leap-second table (28 steps, MJDs, expiry MJD 61584 = 2027-06-28) | ✔ |
| 70° N, 2026-07-27: set 23:44:30, no rise, 23.63 h | ✔ |
| Refraction at 0°, −2°, 45° (28.98′, 44.54′, 1.015′), and 37.74′ at −0.8956° | ✔ (by hand) |
| Cache footprint 1,048 B/segment, 67 KB/thread | ✔ |

---

## 5. Performance analysis

### 5.1 Where the 420 ns go (warm cache, best of 7, ns/call)

Each stage was timed on its own in a tight loop. Such timings are not strictly additive, because out-of-order execution overlaps work differently in isolation. Two rows are derived by subtraction and are marked "~".

| Stage | ns | What is inside |
|---|---|---|
| `Time::tt()` + `Time::ut1()` | 7 | leap-table `upper_bound`, 2 × `floor` (DLL) |
| `detail::earth_state` (memo miss) | **66** | 2 × emutls, Clenshaw 24 steps × 5 quantities (SSE2) |
| `detail::earth_state` (memo hit) | 9 | 1 × emutls + 40-byte copy (**paid on every position**) |
| `earth::nutation` wrapper | ~10 | Laskar polynomial |
| apparent place (`sun::apparent`, memo hit) | **~80** | `fmod` on L·180/π (up to 1.1e6°), FK5 `sincos`, 2 × `norm360`, `to_equatorial` (3 `sincos` + `tan` + `asin` + `atan2`) |
| `earth::lst_deg` | 20 | GMST (`fmod` + `norm360`), `cos ε`, `norm360` |
| `sky::parallax` | **86** | `geocentric_observer` (`atan`, `tan`, `cos`, `sin`, `cos`, `sin`), `sin π`, `sincos H`, `sincos δ`, 2 × `atan2`, `cos Δα` |
| `sky::diurnal_aberration` | **61** | **`geocentric_observer` again** (6 calls), `cos`, `cos`, `sin`, `sin`, `norm360` |
| `sky::to_horizontal` | 45 | `wrap180` (`fmod`), 3 × `sincos`, `asin`, `atan2` |
| `sky::at_elevation` | 15 | `pow`, per call, for a constant |
| `sky::refraction` | 6 | `tan` |
| **Total `events::altitude_deg`** | **420** (measured end to end) | ≈ 46 transcendental calls + ~8 `fmod` + 2–3 `floor` + 3 emutls, all indirect (counted from the code; revision 1 said 38 / 6 / 6) |

**Key observation:** The ephemeris, the part everyone assumes is expensive, is only **16%** of the cost. **53% is the observer stage**, and **roughly 65% of the total is libm calls** (revision 1 said ~75%). The unit costs are `sin` ≈ 4 ns, `atan2` ≈ 5.6 ns, `fmod` 7–12 ns, `floor` 2.4 ns and `pow` ≈ 15 ns, and there are ~57 such calls.

### 5.2 The hard floor: Clenshaw latency

Clenshaw is a serial recurrence, `b ← 2x·b₁ − b₂ + c`. With contraction off, each step is a **mul → sub → add** chain: 3 × 3 cycles on Zen 4, and 3 × 4 on Intel. At degree 24 that is **~216 cycles ≈ 43 ns at 5 GHz**, whatever the SIMD width. **At the current degree, the recurrence alone uses ~45% of a 100 ns budget.** The critical path must be shortened (PERF-04), not only widened.

### 5.3 `events::day` (7.4 µs)

Link-time wrapping counted, per day at |φ| ≤ 60°:

- **44.6** `earth_state` calls
- **18.8** `sky::observe` calls

That is **~22 geocentric evaluations per day**. The transit altitude reuses the transit state, so one `observe` call has no geocentric evaluation of its own:

| Step | Evaluations |
|---|---|
| Transit (Newton with fixed slope, including the first guess) | ~4 |
| Classification at ±12 h (always, even at the equator) | 2 |
| Each crossing (guess, bracket walk, Illinois) | ~8 |

### 5.4 Cold path

- A random instant builds a segment: **~460 µs**, about 1,000× the warm cost.
- Direct VSOP87D + IAU 1980 evaluation: the per-node cost is **not reliably measured**. A separate 200-call timing gave ~40 µs per call, which is inconsistent with the 460 µs per build above (25 nodes). The figure needs the cold benchmark of TST-03.
- The DCT cosine table is recomputed per segment (3,125 `cos` ≈ 12 µs): small, but free to remove.

---

## 6. Optimisation plan (precision-preserving)

All gains in this section are **estimates** built from the measured unit costs of §5. None has been implemented or measured. Priority: behind every Phase 0 correctness item. The sub-0.1 µs single-position goal is optional (see §0), while PERF-08 has direct value for batch work.

Each item carries a **precision class**:

- **[B]** Bit-identical results.
- **[R]** Rounding order changes. Accuracy is the same or better, but last bits differ, so the item must pass the extended validation of TST-01 before it lands.

| ID | Item | Class | Est. gain (per position) |
|---|---|---|---|
| **PERF-01** | **Hoist observer invariants.** `geocentric_observer` is computed twice per call (12 transcendental calls), `sin φ`/`cos φ` are recomputed, and `pow` in `at_elevation` runs per call. Precompute once per observer, through an internal one-entry memo keyed on `Observer`, or an additive `PreparedObserver` overload. | [B] | −80 ns |
| **PERF-02** | **Vector observer pipeline.** Replace Meeus 40.2/40.3 (2 × `atan2` + `cos Δα`), the separate diurnal aberration and the spherical `to_horizontal` with one vector path: Sun unit vector in the hour-angle frame (1 `sincos H`), exact topocentric subtraction of the observer vector (rigorous, the same model as Meeus 40), diurnal aberration as a κρcosφ′ east-vector addition, rotation to East-North-Up by precomputed `sin/cos φ`, then `az = atan2(e, n)`, `alt = atan2(u, hypot(e, n))`, refraction `tan`. Goes from ~26 calls to ~5. | [R] | −110 ns |
| **PERF-03** | **Fit what you use.** **Add** cache lanes for the **apparent geocentric unit vector in the true equator and equinox of date** (x, y, z) and the equation of the equinoxes, **alongside** L, B, R, Δψ and Δε. *Revision 1 said "instead of", which would break the public `sun::geometric`, `sun::apparent_ecliptic` and `earth::nutation`: they need L, B, Δψ and Δε.* That makes 9 quantities. All are smooth and the vector components are bounded. On the position path, this removes: the FK5 `sincos`, 2 × `norm360` including the `fmod` on ~1e6°, the aberration, the whole of `to_equatorial` (9 calls), `cos ε` and Laskar. `sun::apparent` then needs only `atan2` + `asin` when RA/Dec are requested. Extra lanes cost throughput, not latency; they also add ~80% to the size of each segment. | [R] | −80 ns |
| **PERF-04** | **Shorten the Clenshaw critical path.** (a) Reassociate `b₀ = (c − b₂) + 2x·b₁`: `c − b₂` leaves the chain, so each step is mul + add, −33% latency. (b) Lay the quantities out in 64-byte-aligned rows padded to a multiple of 4 (9 lanes pad to 12), so AVX2 takes 3 ymm per step (x86-64-v3 option). (c) Evaluate 8-day segments at the degree that keeps cache_check at PASS (expected ~16): the chain is −33% again, at the cost of 2× memory per day and ~35% more node evaluations when cold. (d) Research option: per-segment monomial basis with Estrin evaluation (depth ~5). Viable because the significant terms have ωh ≤ 5.4, but the conversion must be done in extended precision and validated. | [R] | 66 → ~20–25 ns |
| **PERF-05** | **Remove emulated TLS from the hot path.** Take the TLS address once per public call and pass a `Cache&` down, with the memo in the same block. Better: an explicit, additive `spp::Ephemeris` context object that owns the cache, with the `thread_local` default kept for the current API. | [B] | −12 ns |
| **PERF-06** | **Remove library `floor`/`fmod` from bounded reductions.** For angle sums known to lie in (−720°, 720°), branch reduction is exact (Sterbenz). `floor` for \|x\| < 2⁵² via `cvttsd2si` + compare is exact, or use `roundsd` under an x86-64-v2 option. GMST's `fmod(r_head·days, 360)` depends only on the day, so compute it once per `Time`. | [B] (exact ops) | −25 ns |
| **PERF-07** | **Build.** `-fno-math-errno` (results unchanged, drops errno paths and allows `sqrt` inlining); IPO/LTO across the 12 translation units (verify that `-ffp-contract=off` is honoured at LTO link, and pass it at link too); an optional `SPP_ARCH=x86-64-v3` preset; default `CMAKE_BUILD_TYPE=Release` when unset (today a plain `cmake -B build` gives `-O0` silently). | [B] | −10–20 ns |
| **PERF-08** | **Events solver.** Safeguarded Newton with the analytic derivative dh/dt = −cos φ cos δ sin H · dH/dt / cos h, seeded by the analytic guess (with parallax, refraction and semidiameter folded in), keeping the bracket and falling back to Illinois: ~3 evaluations per crossing instead of ~8. Skip the ±12 h classification evaluations when the analytic lower-culmination bound is far from the threshold. Transit: use the slope 360.9856 − dα/dt from the previous iterate. Together, ~22 → ~10 evaluations per day. | [R] (same tolerance) | `day`: 7.4 µs → ~1 µs (with PERF-01…06) |
| **PERF-09** | **Cold path.** Precompute the DCT cosine table (constexpr). Add a `prefill(from, to)` hook, parallelizable per segment. Document the random-access cost next to the headline. Optional: a build-time coefficient table for a configurable window (e.g. 1900–2100 ≈ 4,600 segments × 1 KB ≈ 4.6 MB). | [B] | cold: −3% (table); prefill removes the stall from the timed path |
| **PERF-10** | **Batch API (additive).** `sun::horizontal(std::span<const Time>, const Observer&, std::span<Horizontal>)` and the geocentric equivalent, interleaving 4–8 instants so that their Clenshaw chains overlap explicitly. *Revision 1 claimed that the out-of-order window cannot overlap independent calls across the DLL calls. That is unmeasured and doubtful: Zen 4's out-of-order window is large. Measure a plain loop against an interleaved batch before building this.* | [B] vs. single call | throughput ≤ 50 ns/position (hypothesis) |

### 6.1 Projected single-call budget after PERF-01…07

| Stage | ns |
|---|---|
| Time → TT, UT1 (cached offsets) | 4 |
| TLS/memo (one access) | 2 |
| Clenshaw, 9 lanes (padded to 12), reassociated, AVX2 (degree 24 / 16) | 28 / 18 |
| GMST (per-day part cached, no `fmod`) | 5 |
| `sincos(H)` | 9 |
| Topocentric + aberration + ENU (vector arithmetic) | 8 |
| `atan2` × 2 + `hypot` | 14 |
| Refraction (`tan`) | 6 |
| **Total** | **~76 / ~66 ns** |

That is below 0.1 µs with ~25–35% headroom. The remaining floor is the ~5 libm calls through the UCRT DLL. Going further would require vetted in-house kernels, which is **not recommended**: correctly rounded kernels are a project in their own right, and a precision risk.

### 6.2 Precision guard for all [R] items

No [R] change lands until TST-01 shows, over 1000 BC–3000 AD:

- **error against the extended-precision reference no worse than 1.0.1's** (max, RMS and bias, per quantity);
- no degradation of any cache_check column;
- event instants within 1 µs of 1.0.1's on a golden set of 10⁴ days.

*Revision 1 required "position differences ≤ 1e-9″ against the 1.0.0 pipeline". That cannot be met: the double-precision noise of the pipeline itself reaches 1.2e-5″ in L at the ends of the date range, so any change in rounding order differs from 1.0.0 by about that much while being equally accurate.*

The baseline is **1.0.1** (after Phase 0), not 1.0.0, because BUG-09 changes event instants by tens of seconds.

---

## 7. Other findings

### API

| ID | Sev. | Finding |
|---|---|---|
| API-01 | S3 | `Instant` public aggregate without an invariant (root cause of BUG-01). |
| ~~API-02~~ | — | **Withdrawn.** Revision 1 said the README implies that `spp/spp.hpp` includes the `spp/model/*` headers. It does not: the README says "include `spp/spp.hpp`, **or individual headers**". |
| API-03 | S4 | `events::crossing(transit, …)` silently assumes that its first argument is a transit. The analytic guess is measured from it, and the bracket logic assumes f ≥ 0 there. Name it or check it (\|H\| small) in debug builds. |
| API-04 | S4 | The pipeline is duplicated in `sun::horizontal` and `events::(anon)::geocentric/altitude_from`. Consolidate it, and let PERF-02/03 land in one place. |
| API-05 | S4 | The estimated DUT1 clamp (±0.9 s) can create a UT1 discontinuity if the ΔT model drifts; `shifted()` re-estimates it on every step. Harmless today; keep it in mind if the ΔT table is refreshed less often than leap seconds. |

### Build

| ID | Sev. | Finding |
|---|---|---|
| BLD-01 | S3 | No default build type: a plain configure yields `-O0`, silently invalidating every performance number. |
| BLD-02 | S4 | `vsop_gen` runs as a host tool from the target toolchain, so cross-compilation breaks. Use `CMAKE_CROSSCOMPILING_EMULATOR` or a host build. |
| BLD-03 | S4 | `-fexcess-precision=standard` has no effect on x86-64 SSE; it is harmless but not load-bearing, as the policy text implies. |
| BLD-04 | S4 | `stdc++exp` is linked for GNU only; Clang with libstdc++ would fail to link `std::print`. |

### Validation and tooling

| ID | Sev. | Finding |
|---|---|---|
| **TST-01** | **S2** | **No end-to-end validation exists.** `spp_cache_check` validates only the five cached quantities. Nothing checks apparent RA/Dec, horizontal coordinates or event instants. *Rewritten in revision 2.* Two different things are needed, and revision 1 conflated them:<br>**(a) Fidelity:** an extended-precision re-implementation of the same pipeline. It proves the code computes its models faithfully; it is the gate for [R] optimisations (§6.2). It does **not** test whether the models or definitions are right, and it would have passed BUG-09.<br>**(b) Correctness:** independent references. SOFA/ERFA for positions, sidereal time and frames. Published almanac or USNO rise/set data **with the event definition checked explicitly**: an offset must be explained by a documented, *correct* definition, not waved through as "convention", which is exactly how BUG-09 hid in the README. Plus a written specification of each event condition, reviewed against the code.<br>**Both** must exist before any [R] optimisation; (b) is what catches definition errors. |
| TST-02 | S3 | `spp_cache_check` passes on `max(cached) ≤ 2·max(direct)`: a comparison of worst cases only. It cannot see a systematic bias well inside the envelope. Add mean and RMS errors, and a signed-bias check. |
| TST-03 | S3 | `spp_bench` takes one timed run, with no repetitions or min/median, no CPU or compiler report, no cold-path case, and one observer and one longitude. It should report: per stage, warm/cold, min-of-N, and machine identification. |
| TST-04 | S4 | No CTest integration. `cache_check`, a golden CLI output file and the event invariants (rise < transit < set, altitude residual) could run with `ctest`. (Test work was deliberately deferred; this is only a pointer.) |

### CLI (demonstration front end; low priority by design)

| ID | Sev. | Finding |
|---|---|---|
| CLI-01 | S4 | `num()` accepts `inf` and `nan` (from `std::from_chars`), which reach BUG-05. |
| CLI-02 | S4 | Negative years print as `-100` (BUG-06). |

---

## 8. Roadmap

### Phase 0 — 1.0.1 "Correctness" (no numerical-model change)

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

### Phase 1 — 1.1 "Free speed" (bit-identical)

| Item | Target |
|---|---|
| PERF-01 observer hoisting | `altitude_deg` ≤ 340 ns |
| PERF-05 single TLS access / context object | −12 ns |
| PERF-06 exact branch reductions, per-day GMST part | −25 ns |
| PERF-07 `-fno-math-errno`, IPO, default Release, `SPP_ARCH` option | −10–20 ns |
| PERF-09 DCT table, prefill hook, documented cold cost | Headline states warm and cold |
| TST-03 bench overhaul | Per-stage, warm/cold, min-of-N, machine ID |
| **Exit criterion** | **≤ 280 ns warm (estimate), bit-identical outputs to 1.0.1 on the golden set** |

### Phase 2 — 1.2 "Sub-0.1 µs" (optional; rounding-order changes, gated by TST-01)

No known use case requires this phase (see §0). Schedule it after Phase 3's PERF-08 if batch throughput is the priority.

| Item | Target |
|---|---|
| PERF-03 fit the apparent vector + EoE (+ Δψ, Δε for the public API) | Removes ~80 ns |
| PERF-02 vector observer pipeline | Removes ~110 ns |
| PERF-04 Clenshaw reassociation + 9-lane AVX2 layout (padded to 12); evaluate 8-day/deg-16 | Clenshaw ≤ 25 ns |
| **Exit criterion** | **< 100 ns warm single position (target 70 ns); §6.2 gate met (error no worse than 1.0.1 against the reference); cache_check PASS on all quantities** |

### Phase 3 — 1.3 "Events and batch"

| Item | Target |
|---|---|
| PERF-08 safeguarded Newton, conditional classification | ≤ 10 evaluations/day; `events::day` ≤ 1.2 µs |
| PERF-10 batch API | ≤ 50 ns/position in batches of ≥ 64 |
| TST-04 CTest | cache_check + golden + invariants in CI |

---

## 9. Reviewer's notes

1. **The expensive part is not the ephemeris.** The design put its effort, rightly, into making VSOP87D cheap. The result is that the "cheap" parts (frame conversions in degrees, spherical-trigonometry round trips, observer geometry recomputed per call) now cost 5× the ephemeris. The next gains come from treating the pipeline as linear algebra on unit vectors and converting to angles once, at the end.

2. **The double memo is a symptom.** `earth_state` is memoized because the API asks for nutation and the Sun separately at the same instant. A single "geocentric state at instant" object (it already exists privately in `events.cpp` as `Geocentric`) should be the unit of work. PERF-03 then makes it one Clenshaw pass.

3. **"Strict IEEE 754" should be stated precisely.** The project controls its own arithmetic well: no contraction, no fast-math, split time, exact GMST reduction. It does not control libm. Saying so explicitly strengthens the precision story; it does not weaken it.

4. **A precision-first library needs an end-to-end reference, and an independent one.** The cache check is excellent at what it does. Every other accuracy statement in the README rests on reasoning or one-off measurements. TST-01 is the prerequisite for every [R] optimisation in this report, and the most valuable single addition to the repository. Checking that the code agrees with itself in higher precision is not enough (see 7).

5. **Performance numbers need their context.** State the CPU, compiler, warm or cold, and access pattern next to every figure. The same code is 0.43 µs or 460 µs depending on the access pattern.

6. **Data tables need a provenance and refresh process.** The ΔT table (BUG-02) and the leap-second table (expires 2027-06-28) are the two things that silently go stale. Each should cite its exact source file and retrieval date, and carry a comment explaining how to refresh it.

7. **Precision of computation is not correctness of definition.** BUG-09 is computed to 1 µs, and it is wrong by tens of seconds. Every number in the README's almanac table was internally consistent. The error was in the sentence defining the event, and neither the code's self-checks nor revision 1 of this audit questioned that sentence. Each physical condition the library solves for (sunrise, twilight, transit, day type) needs a written specification that is reviewed against the code, independently of how precisely the code solves it.

8. **Match the effort to the use.** Interactive use is already fast enough in 1.0.0 (one position per frame, ~0.46 ms worst case cold). Correctness items (BUG-09, BUG-02, BUG-01) and the batch solver (PERF-08) deliver more than the symbolic sub-0.1 µs target.

---

## Appendix A — Reproduction notes

All probes were throwaway programs compiled outside the repository with:

```
g++ -std=c++20 -O3 -ffp-contract=off -I include -I src -I build/release/generated probe.cpp build/release/libspp.a
```

- Evaluation counts: `-Wl,--wrap=` on the mangled `spp::detail::earth_state` and `spp::sky::observe` symbols.
- GMST exactness: 3,000 random instants, 1000 BC–3000 AD, compared in exact rational arithmetic.
- VSOP87D spectrum: parsed directly from `data/VSOP87D.ear`.
- ΔT reference: USNO `deltat.data`, 1 January values, retrieved 2026-09-30 (https://maia.usno.navy.mil/ser7/deltat.data) through a summarising web fetch; the raw file still needs checking (BUG-02).
- Timings: best of 7 runs of 20,000 calls, warm cache, the instants of `tools/bench.cpp`.
- BUG-09: computed by hand from Spp's Saemundsson formula and the README §12 values; the per-location biases are scaled from the README §13.1 table (factor 0.055° / 0.062°), not re-measured.

## Appendix B — Revision history

**Revision 2 (2026-09-30)**, after an external review of revision 1 and a self-review:

| Change | Detail |
|---|---|
| Added | **BUG-09 (S1)**: the sunrise/sunset condition refracts the center, not the upper limb; the upper limb is 2.75′ below the horizon at the computed instant; sunrise ~13–43 s early and sunset as much late. Placed first in Phase 0. |
| Rewritten | **TST-01**: split into fidelity (extended precision, the same models) and correctness (independent references and a checked definition). Revision 1's first-cut criterion would have passed BUG-09. |
| Corrected | **§6.2 gate**: "≤ 1e-9″ against 1.0.0" was unattainable; replaced by "error no worse than 1.0.1 against the reference". |
| Corrected | **PERF-03**: add lanes (9 quantities) rather than replace them; "instead of" would have broken `sun::geometric`, `apparent_ecliptic` and `earth::nutation`. §6.1 and PERF-04(b) updated to match. |
| Corrected | **CLM-05**: revision 1 double-counted; the Sun's barycentric motion cancels to first order. Only the Earth–EMB term (~0.0085″) is missing; the README bound holds. Downgraded to S4. |
| Corrected | **CLM-08**: the benefit of the offset is in the coefficient fit, not the Clenshaw accumulation. |
| Corrected | **Call counts**: ~46 transcendental calls, ~8 `fmod` and 2–3 `floor` per position (was 38 / 6 / 6); libm share ~65% (was ~75%). |
| Corrected | **BUG-02** 2022 error row (−0.0045 s, not 0.00); provenance caveat added. |
| Corrected | **§5.3** transit evaluations ~4, not 3.5. |
| Softened | **T4 / CLM-02**: FMA3 run-time dispatch marked unverified; CLM-02 now rests on the cross-platform libm difference. |
| Softened | **BUG-03**: the affected band is narrower than 0.2°; cases observed only at exactly ±90°. |
| Downgraded | **BUG-04** S3 → S4: practically unreachable with real inputs. |
| Downgraded | **CLM-03, CLM-07**: "not reproduced", not "false"; the in-audit cold-path timings are inconsistent with each other. |
| Withdrawn | **API-02**: the README does say "or individual headers". |
| Qualified | **PERF-10** premise (the out-of-order window) marked as an unmeasured hypothesis; all PERF gains marked as estimates; the method line no longer claims that every claim was re-measured. |
| Added | Relevance of the 0.1 µs goal (§0, §6, Phase 2 marked optional); reviewer's notes 7 and 8. |
