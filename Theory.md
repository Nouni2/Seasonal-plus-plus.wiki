This section documents every physical model and algorithm in the engine, with
the exact formulas, constants and operation choices used by the code.
Throughout:

- φ is the observer's geodetic latitude, λ<sub>obs</sub> the longitude (East
  positive), h<sub>e</sub> the height above the ellipsoid.
- λ, β are ecliptic longitude and latitude; α, δ right ascension and
  declination; h, A altitude and azimuth; H the hour angle.
- T is Julian centuries of TT since J2000.0, and t = T/10 Julian millennia.

## 1. Pipeline

```
UTC ──(+DUT1)──► UT1 ──(+ΔT)──► TT
                  │               ├─► VSOP87D Earth L, B, R ─► geometric Sun λ, β, R      §3, §4
                  │               ├─► nutation Δψ, Δε ; obliquity ε₀, ε = ε₀ + Δε        §5, §6
                  │               └─► apparent λ = λ + Δψ − aberration ─► α, δ            §7, §8
                  └─► GMST ─► + Δψ cos ε ─► GAST ─► + λobs ─► LST ─► H = LST − α        §9
                                                                        │
  α, δ, H, observer (WGS84) ─► parallax ─► diurnal aberration ─► α′, δ′ ─► h, A ─► refraction ─► h_app   §10–§12
                                                                                        │
                                                        root finding in time ─► events   §13
```

Every stage exists as a public function (see [API overview](Library-API#api-overview)),
so any intermediate quantity can be obtained on its own.

## Pages

| § | Page |
|---|---|
| 2 | [Time and ΔT](Time-and-Delta-T): Julian Dates, calendar conversion, time scales, ΔT |
| 3–8 | [Solar position](Solar-Position): VSOP87D, geometric Sun, nutation, obliquity, aberration, ecliptic → equatorial |
| 9 | [Sidereal time](Sidereal-Time): GMST, GAST, local sidereal time, hour angle |
| 10–12 | [Observer corrections](Observer-Corrections): parallax, diurnal aberration, horizontal coordinates, refraction |
| 13 | [Events](Events): definitions, one day, transit, crossings |
