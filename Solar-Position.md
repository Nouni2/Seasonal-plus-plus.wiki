VSOP87 (Bretagnon & Francou 1988) is a semi-analytical theory of the planets.
Version D gives heliocentric spherical coordinates referred to the dynamical
ecliptic and equinox **of date**, so general precession is built into the
series. The body used is the Earth itself (not the Earth–Moon barycenter), so
the Moon's perturbation of the Earth is included.

Each coordinate X ∈ {L, B, R} is a Poisson series in t (Julian millennia of
TT):

$$
X(t) = \sum_{n=0}^{5} t^{\,n} \sum_{i} A_{n,i} \cos\!\left(B_{n,i} + C_{n,i}\,t\right),
$$

with L and B in radians and R in astronomical units. Spp evaluates the full
series, with no truncation:

| Block | t⁰ | t¹ | t² | t³ | t⁴ | t⁵ | Total |
|---|---|---|---|---|---|---|---|
| L (longitude) | 559 | 341 | 142 | 22 | 11 | 5 | 1,080 |
| B (latitude) | 184 | 99 | 49 | 11 | 5 | — | 348 |
| R (radius vector) | 526 | 292 | 139 | 27 | 10 | 3 | 997 |
| | | | | | | | **2,425** |

- L is returned unwrapped: its t¹ block contains the mean motion
  (≈ 6283.08 rad per millennium), so |L| reaches about 6.3 × 10³ rad at
  3000 AD and 1.9 × 10⁴ rad at 1000 BC.
  It is reduced to [0°, 360°) only when converted to the Sun's longitude.
- The fastest term in the Earth series has C = 327,574 rad per millennium, a
  period of 7.0 days, and an amplitude between 10⁻¹⁰ and 10⁻⁸ rad. Every term
  with amplitude above 10⁻⁸ rad has a period of at least 9.4 days. These
  figures set the Chebyshev segment design ([Numerical methods](Numerical-Methods#chebyshev-earth-state)).

## VSOP87D tables

The data file `data/VSOP87D.ear` holds, per term, index columns and the
coefficients S, K, A, B, C. Only A, B and C are needed for the reduced form
above. At build time `tools/vsop_gen`:

1. Parses each block header (variable 1/2/3 = L/B/R, power of t, term count)
   and checks the counts, duplicate blocks and malformed lines.
2. Parses A, B, C with `std::from_chars`, which rounds correctly: each value is
   the double nearest to the decimal in the file.
3. Writes them as hex-float literals, which the compiler reads back
   bit-for-bit. No decimal round trip can alter a coefficient.

# 4. Geometric geocentric Sun

In the heliocentric ecliptic frame, the Earth is at

$$
\mathbf{r}_\oplus = R\,(\cos B\cos L,\ \cos B\sin L,\ \sin B).
$$

The Sun seen from the Earth is at −**r**<sub>⊕</sub>. Negating a unit vector
maps (L, B) to (L + 180°, −B), so the geometric geocentric position is

$$
\lambda = L + 180^\circ \pmod{360^\circ},\qquad \beta = -B,\qquad \Delta = R .
$$

Spp uses this closed form directly. Building the rectangular vector, negating
it and converting back with atan2 gives the same angles, with more rounding.

β is tiny (the Earth's heliocentric latitude on the ecliptic of date stays
below 1.3″ over 1000 BC–3000 AD), but it is kept throughout.

**FK5 frame.** VSOP87 is referred to the dynamical ecliptic and equinox, which
differ slightly from the FK5 system that the IAU 1982 sidereal time (§9) is
defined in. The position is rotated to FK5 (Meeus 25.9), with T in Julian
centuries of TT:

$$
\lambda' = \lambda - 1.397^\circ T - 0.00031^\circ T^2,\qquad
\Delta\lambda = -0.09033'',\qquad
\Delta\beta = 0.03916''\,(\cos\lambda' - \sin\lambda').
$$

`sun::geometric` returns the FK5 position, so the Sun's right ascension and
GMST are in the same frame.

# 5. Nutation

Nutation is the short-period motion of the Earth's rotation axis, caused
mainly by the Moon's torque on the equatorial bulge. It shifts the true
equinox along the ecliptic by Δψ (nutation in longitude) and tilts the true
equator by Δε (nutation in obliquity).

Spp uses the IAU 1980 theory with its full series of 106 terms. Through the
Chebyshev cache (see [Numerical methods](Numerical-Methods#chebyshev-earth-state)) the full
series costs nothing more per query than a truncated one would. The five
fundamental luni-solar arguments (Meeus 22.1), in degrees, with T in Julian
centuries of TT, each reduced modulo 360°:

| Argument | Meaning | Value (°) |
|---|---|---|
| D | Mean elongation of the Moon from the Sun | 297.85036 + 445267.111480T − 0.0019142T² + T³/189474 |
| M | Mean anomaly of the Sun | 357.52772 + 35999.050340T − 0.0001603T² − T³/300000 |
| M′ | Mean anomaly of the Moon | 134.96298 + 477198.867398T + 0.0086972T² + T³/56250 |
| F | Moon's argument of latitude | 93.27191 + 483202.017538T − 0.0036825T² + T³/327270 |
| Ω | Longitude of the Moon's ascending node | 125.04452 − 1934.136261T + 0.0020708T² + T³/450000 |

Each term i has an argument θ<sub>i</sub> = d·D + m·M + m′·M′ + f·F + ω·Ω, and

$$
\Delta\psi = \sum_i (S_i + S'_i\,T)\,\sin\theta_i,\qquad
\Delta\varepsilon = \sum_i (C_i + C'_i\,T)\,\cos\theta_i ,
$$

with coefficients in units of 0.0001″. The full series has 106 terms,
listed here in the order of the source table (Seidelmann 1992, Table
3.222.1), exactly as compiled into `src/model/iau1980_terms.hpp`:

| # | d | m | m′ | f | ω | S | S′ | C | C′ |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | 1 | −171996 | −174.2 | 92025 | 8.9 |
| 2 | 0 | 0 | 0 | 0 | 2 | 2062 | 0.2 | −895 | 0.5 |
| 3 | 0 | 0 | −2 | 2 | 1 | 46 | 0 | −24 | 0 |
| 4 | 0 | 0 | 2 | −2 | 0 | 11 | 0 | 0 | 0 |
| 5 | 0 | 0 | −2 | 2 | 2 | −3 | 0 | 1 | 0 |
| 6 | −1 | −1 | 1 | 0 | 0 | −3 | 0 | 0 | 0 |
| 7 | −2 | −2 | 0 | 2 | 1 | −2 | 0 | 1 | 0 |
| 8 | 0 | 0 | 2 | −2 | 1 | 1 | 0 | 0 | 0 |
| 9 | −2 | 0 | 0 | 2 | 2 | −13187 | −1.6 | 5736 | −3.1 |
| 10 | 0 | 1 | 0 | 0 | 0 | 1426 | −3.4 | 54 | −0.1 |
| 11 | −2 | 1 | 0 | 2 | 2 | −517 | 1.2 | 224 | −0.6 |
| 12 | −2 | −1 | 0 | 2 | 2 | 217 | −0.5 | −95 | 0.3 |
| 13 | −2 | 0 | 0 | 2 | 1 | 129 | 0.1 | −70 | 0 |
| 14 | −2 | 0 | 2 | 0 | 0 | 48 | 0 | 1 | 0 |
| 15 | −2 | 0 | 0 | 2 | 0 | −22 | 0 | 0 | 0 |
| 16 | 0 | 2 | 0 | 0 | 0 | 17 | −0.1 | 0 | 0 |
| 17 | 0 | 1 | 0 | 0 | 1 | −15 | 0 | 9 | 0 |
| 18 | −2 | 2 | 0 | 2 | 2 | −16 | 0.1 | 7 | 0 |
| 19 | 0 | −1 | 0 | 0 | 1 | −12 | 0 | 6 | 0 |
| 20 | 2 | 0 | −2 | 0 | 1 | −6 | 0 | 3 | 0 |
| 21 | −2 | −1 | 0 | 2 | 1 | −5 | 0 | 3 | 0 |
| 22 | −2 | 0 | 2 | 0 | 1 | 4 | 0 | −2 | 0 |
| 23 | −2 | 1 | 0 | 2 | 1 | 4 | 0 | −2 | 0 |
| 24 | −1 | 0 | 1 | 0 | 0 | −4 | 0 | 0 | 0 |
| 25 | −2 | 1 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 26 | 2 | 0 | 0 | −2 | 1 | 1 | 0 | 0 | 0 |
| 27 | 2 | 1 | 0 | −2 | 0 | −1 | 0 | 0 | 0 |
| 28 | 0 | 1 | 0 | 0 | 2 | 1 | 0 | 0 | 0 |
| 29 | 1 | 0 | −1 | 0 | 1 | 1 | 0 | 0 | 0 |
| 30 | −2 | 1 | 0 | 2 | 0 | −1 | 0 | 0 | 0 |
| 31 | 0 | 0 | 0 | 2 | 2 | −2274 | −0.2 | 977 | −0.5 |
| 32 | 0 | 0 | 1 | 0 | 0 | 712 | 0.1 | −7 | 0 |
| 33 | 0 | 0 | 0 | 2 | 1 | −386 | −0.4 | 200 | 0 |
| 34 | 0 | 0 | 1 | 2 | 2 | −301 | 0 | 129 | −0.1 |
| 35 | −2 | 0 | 1 | 0 | 0 | −158 | 0 | −1 | 0 |
| 36 | 0 | 0 | −1 | 2 | 2 | 123 | 0 | −53 | 0 |
| 37 | 2 | 0 | 0 | 0 | 0 | 63 | 0 | −2 | 0 |
| 38 | 0 | 0 | 1 | 0 | 1 | 63 | 0.1 | −33 | 0 |
| 39 | 0 | 0 | −1 | 0 | 1 | −58 | −0.1 | 32 | 0 |
| 40 | 2 | 0 | −1 | 2 | 2 | −59 | 0 | 26 | 0 |
| 41 | 0 | 0 | 1 | 2 | 1 | −51 | 0 | 27 | 0 |
| 42 | 2 | 0 | 0 | 2 | 2 | −38 | 0 | 16 | 0 |
| 43 | 0 | 0 | 2 | 0 | 0 | 29 | 0 | −1 | 0 |
| 44 | −2 | 0 | 1 | 2 | 2 | 29 | 0 | −12 | 0 |
| 45 | 0 | 0 | 2 | 2 | 2 | −31 | 0 | 13 | 0 |
| 46 | 0 | 0 | 0 | 2 | 0 | 26 | 0 | −1 | 0 |
| 47 | 0 | 0 | −1 | 2 | 1 | 21 | 0 | −10 | 0 |
| 48 | 2 | 0 | −1 | 0 | 1 | 16 | 0 | −8 | 0 |
| 49 | −2 | 0 | 1 | 0 | 1 | −13 | 0 | 7 | 0 |
| 50 | 2 | 0 | −1 | 2 | 1 | −10 | 0 | 5 | 0 |
| 51 | −2 | 1 | 1 | 0 | 0 | −7 | 0 | 0 | 0 |
| 52 | 0 | 1 | 0 | 2 | 2 | 7 | 0 | −3 | 0 |
| 53 | 0 | −1 | 0 | 2 | 2 | −7 | 0 | 3 | 0 |
| 54 | 2 | 0 | 1 | 2 | 2 | −8 | 0 | 3 | 0 |
| 55 | 2 | 0 | 1 | 0 | 0 | 6 | 0 | 0 | 0 |
| 56 | −2 | 0 | 2 | 2 | 2 | 6 | 0 | −3 | 0 |
| 57 | 2 | 0 | 0 | 0 | 1 | −6 | 0 | 3 | 0 |
| 58 | 2 | 0 | 0 | 2 | 1 | −7 | 0 | 3 | 0 |
| 59 | −2 | 0 | 1 | 2 | 1 | 6 | 0 | −3 | 0 |
| 60 | −2 | 0 | 0 | 0 | 1 | −5 | 0 | 3 | 0 |
| 61 | 0 | −1 | 1 | 0 | 0 | 5 | 0 | 0 | 0 |
| 62 | 0 | 0 | 2 | 2 | 1 | −5 | 0 | 3 | 0 |
| 63 | −2 | 1 | 0 | 0 | 0 | −4 | 0 | 0 | 0 |
| 64 | 0 | 0 | 1 | −2 | 0 | 4 | 0 | 0 | 0 |
| 65 | 1 | 0 | 0 | 0 | 0 | −4 | 0 | 0 | 0 |
| 66 | 0 | 1 | 1 | 0 | 0 | −3 | 0 | 0 | 0 |
| 67 | 0 | 0 | 1 | 2 | 0 | 3 | 0 | 0 | 0 |
| 68 | 0 | −1 | 1 | 2 | 2 | −3 | 0 | 1 | 0 |
| 69 | 2 | −1 | −1 | 2 | 2 | −3 | 0 | 1 | 0 |
| 70 | 0 | 0 | −2 | 0 | 1 | −2 | 0 | 1 | 0 |
| 71 | 0 | 0 | 3 | 2 | 2 | −3 | 0 | 1 | 0 |
| 72 | 2 | −1 | 0 | 2 | 2 | −3 | 0 | 1 | 0 |
| 73 | 0 | 1 | 1 | 2 | 2 | 2 | 0 | −1 | 0 |
| 74 | −2 | 0 | −1 | 2 | 1 | −2 | 0 | 1 | 0 |
| 75 | 0 | 0 | 2 | 0 | 1 | 2 | 0 | −1 | 0 |
| 76 | 0 | 0 | 1 | 0 | 2 | −2 | 0 | 1 | 0 |
| 77 | 0 | 0 | 3 | 0 | 0 | 2 | 0 | 0 | 0 |
| 78 | 1 | 0 | 0 | 2 | 2 | 2 | 0 | −1 | 0 |
| 79 | 0 | 0 | −1 | 0 | 2 | 1 | 0 | −1 | 0 |
| 80 | −4 | 0 | 1 | 0 | 0 | −1 | 0 | 0 | 0 |
| 81 | 2 | 0 | −2 | 2 | 2 | 1 | 0 | −1 | 0 |
| 82 | 4 | 0 | −1 | 2 | 2 | −2 | 0 | 1 | 0 |
| 83 | −4 | 0 | 2 | 0 | 0 | −1 | 0 | 0 | 0 |
| 84 | −2 | 1 | 1 | 2 | 2 | 1 | 0 | −1 | 0 |
| 85 | 2 | 0 | 1 | 2 | 1 | −1 | 0 | 1 | 0 |
| 86 | 4 | 0 | −2 | 2 | 2 | −1 | 0 | 1 | 0 |
| 87 | 0 | 0 | −1 | 4 | 2 | 1 | 0 | 0 | 0 |
| 88 | −2 | −1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 89 | −2 | 0 | 2 | 2 | 1 | 1 | 0 | −1 | 0 |
| 90 | 2 | 0 | 2 | 2 | 2 | −1 | 0 | 0 | 0 |
| 91 | 2 | 0 | 1 | 0 | 1 | −1 | 0 | 0 | 0 |
| 92 | −2 | 0 | 0 | 4 | 2 | 1 | 0 | 0 | 0 |
| 93 | −2 | 0 | 3 | 2 | 2 | 1 | 0 | 0 | 0 |
| 94 | −2 | 0 | 1 | 2 | 0 | −1 | 0 | 0 | 0 |
| 95 | 0 | 1 | 0 | 2 | 1 | 1 | 0 | 0 | 0 |
| 96 | 2 | −1 | −1 | 0 | 1 | 1 | 0 | 0 | 0 |
| 97 | 0 | 0 | 0 | −2 | 1 | −1 | 0 | 0 | 0 |
| 98 | −1 | 0 | 0 | 2 | 2 | −1 | 0 | 0 | 0 |
| 99 | 2 | 1 | 0 | 0 | 0 | −1 | 0 | 0 | 0 |
| 100 | −2 | 0 | 1 | −2 | 0 | −1 | 0 | 0 | 0 |
| 101 | 0 | −1 | 0 | 2 | 1 | −1 | 0 | 0 | 0 |
| 102 | −2 | 1 | 1 | 0 | 1 | −1 | 0 | 0 | 0 |
| 103 | 2 | 0 | 1 | −2 | 0 | −1 | 0 | 0 | 0 |
| 104 | 2 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 105 | 4 | 0 | 0 | 2 | 2 | −1 | 0 | 0 | 0 |
| 106 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |

- The dominant term, with argument Ω, has the 18.6-year period of the lunar
  node and an amplitude of 17.2″ in Δψ and 9.2″ in Δε.
- The next largest, 2F − 2D + 2Ω, has a half-year period (1.3″ in Δψ).
- The fastest term, 2D + 2M′ + 2F + 2Ω (row 90), has a period of 4.68 days
  and an amplitude of 0.0001″.

# 6. Obliquity of the ecliptic

The mean obliquity ε₀, the angle between the mean equator and the ecliptic of
date, follows Laskar (1986), valid for |U| < 1 (±10,000 years), with U = T/100:

$$
\begin{aligned}
\varepsilon_0 = {} & 84381.448'' - 4680.93''U - 1.55''U^2 + 1999.25''U^3 - 51.38''U^4 - 249.67''U^5 \\
& - 39.05''U^6 + 7.12''U^7 + 27.87''U^8 + 5.79''U^9 + 2.45''U^{10} .
\end{aligned}
$$

Spp evaluates it in Horner form. The true obliquity, the angle between the
true equator and the ecliptic, is

$$
\varepsilon = \varepsilon_0 + \Delta\varepsilon .
$$

At J2000.0, ε₀ = 23° 26′ 21.448″.

# 7. Aberration and the apparent longitude

Light from the Sun takes about 8.3 minutes to reach the Earth, and the Earth
moves at about 30 km/s across the line of sight. The resulting displacement of
the Sun's apparent direction is annual aberration.

In the heliocentric frame the Sun is at rest, so light-time and aberration are
the same effect seen in two frames. It is applied once.

The displacement in longitude is the Earth's velocity perpendicular to the
Sun's direction, divided by c. For a Keplerian orbit that component is h/R,
with h the constant specific angular momentum, so the 1/R dependence is exact.
The classical constant of aberration, κ = 20.49552″, is defined with the
factor 1/√(1 − e²); writing h in terms of a, e and the period then gives,
with a = 1 AU and no approximation in e,

$$
\Delta\lambda_{\text{ab}} = -\,\kappa\,\frac{1 - e^2}{R} = -\,\frac{20.4898''}{R}
\qquad(\text{Meeus 25.10}),
$$

since 20.49552″ × (1 − 0.0167086²) = 20.4898″. What is neglected is the effect
in latitude, which is proportional to β, and the Sun's own motion about the
barycenter of the solar system.

The apparent ecliptic position is then

$$
\lambda_{\text{app}} = \lambda + \Delta\psi - \frac{20.4898''}{R} \pmod{360^\circ},
\qquad \beta_{\text{app}} = \beta .
$$

Adding Δψ moves the longitude from the mean to the true equinox of date.

# 8. Ecliptic to equatorial

The equatorial frame of date is the ecliptic frame rotated about the equinox
direction (the x axis) by the true obliquity ε. A unit vector
(cos β cos λ, cos β sin λ, sin β) becomes

$$
x' = x,\qquad y' = y\cos\varepsilon - z\sin\varepsilon,\qquad z' = y\sin\varepsilon + z\cos\varepsilon ,
$$

and reading off the angles gives

$$
\sin\delta = \sin\beta\cos\varepsilon + \cos\beta\sin\varepsilon\sin\lambda,
\qquad
\alpha = \operatorname{atan2}\!\left(\sin\lambda\cos\varepsilon - \tan\beta\sin\varepsilon,\ \cos\lambda\right).
$$

The second follows from y′/x′ after dividing both by cos β. sin δ is clamped
to [−1, 1] before the arcsine, and α is reduced to [0°, 360°). The distance is
unchanged.
