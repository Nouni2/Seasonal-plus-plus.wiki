## Error budget

| Source | Size | Affects |
|---|---|---|
| VSOP87D theory (complete series) | ~1″ over several thousand years around J2000 | Solar longitude, latitude, distance |
| Nutation: IAU 1980 full 106-term series | Several hundredths of an arcsecond against IAU 2000A | Apparent place, sidereal time |
| Aberration: omitted Earth motion around Earth-Moon barycenter | < 0.01″ (~0.0085″) | Apparent place |
| Equation of the equinoxes: omitted 1994 complementary terms | < 0.003″ | Sidereal time |
| Polar motion (not applied) | Up to ~0.5″ (15 m) on Earth surface; ~0.03 s in rotation | Hour angle, altitude, event times |
| TT (1972 to 2027-06-28) | Exact (IERS leap-second table, [§2.5](Time-and-Delta-T#25-time-scales)) | Solar position |
| TT outside 1972–2027 | Seconds (modern) to hours (antiquity) → 0.041″ per second | Solar position |
| ΔT prediction after 2026 ([§2.6](Time-and-Delta-T#26-δt)) | Model prediction; uncertainty grows with time | Solar position, estimated DUT1 |
| Estimated DUT1 (1972 to 2026) | Within 6.7 ms of IERS EOP 20 C04 (exact on the 1st of each month) → < 0.1″ | Hour angle, altitude, azimuth, event times |
| DUT1 = 0 before 1972 | UTC treated as UT1 | Hour angle, altitude, azimuth, event times |
| Sunrise/sunset upper-limb vs almanac convention ([§13.1](Events#131-definitions)) | 1.3–5.2 s offset at 0°–60° latitude from atmospheric modeling differences | Rise and set |
| Real atmosphere vs standard refraction model | Often minutes near the horizon | Rise/set, low altitudes |
| Numerical rounding | Below 10⁻⁵″ (see below) | All outputs |

---

## Independent reference measurements

Validation against external standards that share no code with Seasonal++:

| Area | Reference standard | Measured agreement |
|---|---|---|
| Topocentric horizontal coordinates (2000–2026) | JPL DE421 via Skyfield (IAU 2006/2000A) | **≤ 0.064″** in altitude and azimuth across 8 global sites (−78° to +78° lat) |
| Apparent geocentric place (1900–2050) | JPL DE421 apparent place | **≤ 0.31″**; removing FK5 equinox drift (0.274″/century) leaves **0.010″ RMS** |
| Millenary apparent Sun (1000 BC–3000 AD) | JPL DE431 via Swiss Ephemeris | **0.3″** (1900–2100), reaching **3.8″** at 3000 AD |
| IAU 1980 nutation | ERFA `nut80` (IAU SOFA) | **≤ 0.0008 mas** (1900–2100), **≤ 0.008 mas** (1000 BC–3000 AD) |
| IAU 1982 GMST | ERFA `gmst82` (IAU SOFA) | **≤ 0.5 mas** (1900–2100), **≤ 16 mas** (1000 BC–3000 AD) |
| Hour angle across millennia (1000 BC–3000 AD) | ERA(UT1) − α<sub>CIO</sub> (Vondrák 2011 precession) | **≤ 0.16″** (1600–2100); drifts to **25″** at 1000 BC (IAU 1982 GMST property) |
| Leap seconds (1972–2027) | IERS Bulletin C 72 | **Exact** on all 20,267 days |
| Estimated DUT1 (1972–2026) | IERS EOP 20 C04 daily series | **≤ 6.7 ms**; exact on the 1st of each month |
| Refracted upper limb at rise/set | Analytical geometry | **≤ 6.4 × 10⁻⁶″** from horizon |
| Calendar conversions (1000 BC–3000 AD) | Swiss Ephemeris | **Exact** across 20,000 random dates |

---

## Numerical precision

Numerical error is orders of magnitude below physical model error:

- **Ephemeris cache (`spp_cache_check`)**: Evaluated against an 80-bit extended-precision evaluation of the identical series over 1000 BC–3000 AD:

  | Quantity | Direct fp64 | Cached |
  |---|---|---|
  | L (longitude) | 1.2 × 10⁻⁵″ | 1.2 × 10⁻⁵″ |
  | B (latitude) | 3.3 × 10⁻¹¹″ | 3.3 × 10⁻¹¹″ |
  | R (distance) | 1.1 × 10⁻¹³ AU | 9.0 × 10⁻¹⁴ AU |
  | Δψ (nutation in lon) | 1.8 × 10⁻¹⁰″ | 2.0 × 10⁻¹⁰″ |
  | Δε (nutation in obl) | 8.4 × 10⁻¹¹″ | 8.2 × 10⁻¹¹″ |

- **End-to-end pipeline (`spp_pipeline_check`)**: Against an 80-bit reference across the full calendar range:
  - Right ascension / declination: ≤ 9.7 × 10⁻⁶″
  - Topocentric altitude / azimuth: ≤ 1.03 × 10⁻⁵″
  - Event timestamps: ≤ 0.74 µs (≤ 3.8 µs above 60° latitude)
  - Platform reproducibility: x86-64 and aarch64 bit-identical on 20,000 positions.
- **GMST**: Within 1.9 × 10⁻⁷″ of exact rational arithmetic ([§9](Sidereal-Time)).
- **Event solvers**: Transits converge to < 10⁻⁹° hour angle (~0.2 µs). Rise, set, and twilights converge to 1 µs with altitude residuals below 10⁻⁵″.
