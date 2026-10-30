> **Release 1.0.1 status:** 1.0.1 fixes BUG-01 through BUG-09, except BUG-08, which it documents, and corrects the documentation inaccuracies listed below. This page documents the defects identified in 1.0.0 and their resolutions.

---

## 1.0.0 Defects and Resolutions

| ID | Sev | Problem in 1.0.0 | Resolution in 1.0.1 |
|---|---|---|---|
| **BUG-09** | S1 | Sunrise and sunset solved on the refracted center of the Sun, which left the refracted upper limb 161″–167″ below the horizon (sea level) at the computed instants. Sunrise came early and sunset late by 8.5–9.5 s at Quito, 13–15 s at Singapore, 20–25 s in Paris, 30–90 s at Reykjavík, and up to 18 minutes on days next to polar day. | **Resolved**. `events::day` solves for refracted upper-limb altitude = 0°. New public functions `upper_limb_altitude_deg` and `upper_limb_crossing` expose the same condition. |
| **BUG-02** | S2 | The annual observed ΔT table was wrong by up to 0.075 s in 2023–2025. Against IERS EOP 20 C04 since 1972, estimated DUT1 was off by up to 0.12 s (1.8″ of hour angle). | **Resolved**. Monthly IERS EOP 20 C04 table, 1972-01 to 2026-09 (`src/model/delta_t_observed.hpp`); estimated DUT1 within 6.7 ms, exact on the 1st of each month. |
| **BUG-01** | S2 | A hand-built `Instant` with `frac` outside [0, 1) selected the wrong cache segment and extrapolated its fit, up to 179° in right ascension. | **Resolved**. Every public function taking an `Instant` normalizes it first (`src/core/split.hpp`). |
| **BUG-03** | S3 | At ±90° near an equinox, the day type checked only the altitude at transit, so 2026-09-25 at 90° N and 2026-09-20 at 90° S came out as `PolarNight`. | **Resolved**. Classification checks both window edges and solves the remaining crossing. `spp_day_scan` found 0 inconsistencies across 88,330 days at 60°–90°. |
| **BUG-05** | S3 | Invalid civil dates rolled over silently (2026-02-30 → 2026-03-02), and NaN reached an integer conversion (undefined behavior). | **Resolved**. Invalid dates and non-finite inputs throw `std::invalid_argument`. A 26-input probe built with UBSan produced no reports. |
| **BUG-04** | S4 | `norm360` and the right ascension and azimuth wraps could return 360 at rounding boundaries. | **Resolved**. Wraps return values in [0, 360). |
| **BUG-06** | S4 | 1.0.0 wrote year −100 as `-100`. ISO 8601 expanded format requires a sign and at least four digits: `-0100`. | **Resolved**. Years outside 0–9999 are written with a sign and at least four digits. |
| **BUG-07** | S4 | Held DUT1 was evaluated 1.5 days before the 2027-06-28 table boundary, so TT − UTC stepped by 0.506 ms. | **Resolved**. Held DUT1 is taken at the boundary instant; TT − UTC is equal on both sides. |
| **BUG-08** | S4 | A code comment claimed the historical ΔT polynomial pieces join continuously at 1600, 500 and −500. The pieces jump at those joins, by up to −0.251 s at 1600. | **Documented**. The comment states the jumps, and Spp keeps the published pieces. `tools/reference_check.py` (section `delta_t_pieces`) measures them. |

---

## Documentation Inaccuracies Corrected in 1.0.1

- **Throughput metrics**: 1.0.0 gave 0.3 ms per cache segment fill. Performance figures now state compiler and build, with warm and cold costs: `events::altitude_deg` takes 0.48 µs warm and 0.48 ms cold (GCC 15.2.0, release build), and almost every cold call fills a new 16-day segment.
- **Thread safety**: 1.0.0 called the library reentrant. 1.0.1 documents it as thread-safe: each thread keeps its own cache (`thread_local`).
- **Aberration terms**: The missing aberration term is the Earth's motion about the Earth–Moon barycentre: up to 0.010″ in longitude, almost all a monthly term of 0.0093″ amplitude.
- **Tooling**: Added reproducing tools (`tools/readme_numbers.cpp`, `spp_pipeline_check`, `spp_day_scan`, `tools/reference_check.py`).
