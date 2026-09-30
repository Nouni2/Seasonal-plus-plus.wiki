**GMST.** The Greenwich mean sidereal time is the IAU 1982 expression in the
form of Meeus (12.4), with D days and T = D/36525 centuries of **UT1** since
J2000.0:

$$
\theta_0 = 280.46061837 + 360.98564736629\,D + 0.000387933\,T^2 - \frac{T^3}{38710000}\qquad(\text{degrees}).
$$

**Exact reduction.** Evaluated as written, 360.98564736629 × D reaches about
4 × 10⁸° at 1000 BC. A double resolves only about 6 × 10⁻⁸° there, and the
decimal coefficient itself is stored with a relative error of about 10⁻¹⁶.
Spp removes the large part exactly:

1. Split D = D<sub>int</sub> + f, with D<sub>int</sub> = d − 2451545 an
   integer and f the JD fraction.
2. Write 360.98564736629 = 360 + r, r = 0.98564736629. Then
   360·D<sub>int</sub> is a whole number of turns and drops out modulo 360°.
3. Split r = r<sub>head</sub> + r<sub>tail</sub>, where r<sub>head</sub> is r
   rounded to 24 significant bits, so r<sub>head</sub>·D<sub>int</sub> is exact
   for |D<sub>int</sub>| < 2²⁹. Its reduction modulo 360° with `fmod` is also
   exact.
4. θ₀ = 280.46061837 + 360f + fmod(r<sub>head</sub>·D<sub>int</sub>, 360) +
   r<sub>tail</sub>·D<sub>int</sub> + r·f + cubic terms, then reduced to
   [0°, 360°).

The largest intermediate stays below about 10³°. Compared with the formula
evaluated in exact rational arithmetic over 1000 BC–3000 AD, the direct form
errs by up to 3.8 × 10⁻⁴″ and the split form by 1.9 × 10⁻⁷″.

**Apparent and local sidereal time.** The equation of the equinoxes
converts mean to apparent sidereal time:

$$
\mathrm{GAST} = \mathrm{GMST} + \Delta\psi\cos\varepsilon ,\qquad
\mathrm{LST} = \mathrm{GMST} + \lambda_{\text{obs}} + \Delta\psi\cos\varepsilon \pmod{360^\circ}.
$$

The Δψ and ε used here are the same values used for the apparent place
(§5–§7), computed once per instant. The complementary terms added to the
equation of the equinoxes in 1994 (0.00264″ sin Ω + 0.000063″ sin 2Ω) are
not included.

**Hour angle.** H = LST − α, wrapped to [−180°, 180°). It is positive west of
the meridian.
