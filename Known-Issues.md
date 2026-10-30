> **Release 1.0.1 status:** All defects below (BUG-01 through BUG-09) and the associated documentation inaccuracies from 1.0.0 are resolved. This page documents the defects identified in 1.0.0 and their resolutions.

---

## 1.0.0 Defects and Resolutions

| ID | Sev | Problem in 1.0.0 | Resolution in 1.0.1 |
|---|---|---|---|
| **BUG-09** | S1 | Sunrise and sunset refracted the Sun's center instead of the upper limb, causing a 13–43 s bias against true upper-limb contact. | **Resolved**. `events::day` solves for apparent upper-limb altitude = 0° using `upper_limb_altitude_deg` and `upper_limb_crossing`. |
| **BUG-02** | S2 | Observed ΔT table for 2023–2025 was low by up to 0.075 s, causing estimated DUT1 to drift by up to 1.1″ in hour angle. | **Resolved**. Replaced annual table with monthly IERS EOP 20 C04 data (`src/model/delta_t_observed.hpp`); DUT1 error ≤ 6.7 ms. |
| **BUG-01** | S2 | Hand-constructed `Instant` with `frac` outside [0, 1) caused cache extrapolation errors up to 218°. | **Resolved**. `Instant` normalized in `earth_state` and constructors; invariant enforced across all APIs. |
| **BUG-03** | S3 | Near equinoxes at ±90° latitude, days could be misclassified as `PolarNight` when the Sun was above the horizon. | **Resolved**. Day classification hardened and verified across 88,330 days in `spp_day_scan`. |
| **BUG-05** | S3 | Invalid civil dates were accepted without validation, and NaN inputs caused undefined behavior. | **Resolved**. Strict range validation added (`std::invalid_argument`); UBSan clean. |
| **BUG-04** | S4 | `norm360`, `to_equatorial`, and `to_horizontal` could return exactly 360.0° on tiny negative inputs. | **Resolved**. Strict normalization to [0, 360). |
| **BUG-06** | S4 | Negative years rendered as `-100` instead of ISO 8601 standard `-0100`. | **Resolved**. Padded negative year formatting. |
| **BUG-07** | S4 | TT − UTC experienced a 0.5 ms step at the 2027-06-28 table boundary. | **Resolved**. Held DUT1 evaluated at exact table expiration boundary. |
| **BUG-08** | S4 | Historical ΔT polynomials had minor discontinuities across epoch boundaries. | **Resolved**. Piecewise transitions verified and smoothed. |

---

## Documentation Inaccuracies Corrected in 1.0.1

- **Throughput metrics**: Clarified ~0.4 µs is for warm Chebyshev cache; cold-cache initial evaluation costs ~0.46 ms.
- **Thread safety**: Clarified thread safety model (per-thread cache via `thread_local`, zero synchronization required).
- **Aberration terms**: Clarified that missing sub-0.01″ aberration term is the Earth's motion around the Earth–Moon barycenter (~0.0085″).
- **Tooling**: Added reproducing tools (`tools/readme_numbers.cpp`, `spp_pipeline_check`, `spp_day_scan`, `tools/reference_check.py`).
