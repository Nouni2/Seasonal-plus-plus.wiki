The observer is not at the Earth's center. Seen from the surface, the Sun is
displaced by up to its horizontal parallax, about 8.8″.

**Observer position.** On the WGS84 ellipsoid (a = 6,378,137 m,
f = 1/298.257223563, b = a(1 − f)), the point at geodetic latitude φ lies on
the meridian ellipse at (a cos u, b sin u), where u is the reduced latitude:

$$
\tan u = (1 - f)\tan\varphi .
$$

Moving a height h<sub>e</sub> along the ellipsoid normal adds
h<sub>e</sub>(cos φ, sin φ). In units of a, the observer's distance from the
axis and from the equatorial plane are

$$
\rho\cos\varphi' = \cos u + \frac{h_e}{a}\cos\varphi,\qquad
\rho\sin\varphi' = (1 - f)\sin u + \frac{h_e}{a}\sin\varphi .
$$

**Horizontal parallax.** The Sun's equatorial horizontal parallax at distance
R (AU) is π = 8.794″/R, and sin π is the Earth's equatorial radius over the
Sun's distance.

**Shift.** Subtracting the observer's vector from the Sun's geocentric vector
(of length 1/sin π Earth radii) and converting back to angles gives
(Meeus 40.2, 40.3)

$$
\Delta\alpha = \operatorname{atan2}\!\left(-\rho\cos\varphi'\sin\pi\sin H,\ \cos\delta - \rho\cos\varphi'\sin\pi\cos H\right),
$$

$$
\delta' = \operatorname{atan2}\!\left((\sin\delta - \rho\sin\varphi'\sin\pi)\cos\Delta\alpha,\ \cos\delta - \rho\cos\varphi'\sin\pi\cos H\right),
$$

and α′ = α + Δα, reduced to [0°, 360°). The distance is kept.

Because Δα is proportional to sin H, it vanishes at H = 0: parallax does not
move the transit. The parallax shift acts almost entirely on altitude,
lowering the Sun by about π cos h.

**Diurnal aberration.** The observer moves eastward with the Earth's
rotation at v = ω a ρ cos φ′ (ω = 7.292115 × 10⁻⁵ rad/s). To first order in
v/c this displaces the apparent direction toward the east point by

$$
\Delta\alpha = \kappa\,\rho\cos\varphi'\,\frac{\cos H}{\cos\delta},\qquad
\Delta\delta = \kappa\,\rho\cos\varphi'\,\sin H\,\sin\delta,\qquad
\kappa = \frac{\omega a}{c} = 0.320'',
$$

applied to the topocentric position, with H its hour angle. The effect is at
about 0.35″ for the Sun (0.32″/cos δ at the equator). It shifts the
topocentric transit by up to about 0.023 s against the geocentric one, which
defines `events::transit`
([§13.1](Events#131-definitions)).

# 11. Horizontal coordinates

The local frame is obtained by rotating the hour-angle frame about the
east–west axis by 90° − φ. With H′ = LST − α′ (wrapped to [−180°, 180°)), the
Sun's direction has components

$$
\begin{aligned}
\text{north} &= \sin\delta'\cos\varphi - \cos\delta'\cos H'\sin\varphi,\\
\text{east} &= -\cos\delta'\sin H',\\
\text{up} &= \sin\delta'\sin\varphi + \cos\delta'\cos H'\cos\varphi,
\end{aligned}
$$

so

$$
\sin h = \sin\varphi\sin\delta' + \cos\varphi\cos\delta'\cos H',\qquad
A = \operatorname{atan2}(\text{east},\ \text{north}) \pmod{360^\circ}.
$$

A is measured from North through East. sin h is clamped to [−1, 1]. The
latitude is geodetic, so "up" is the ellipsoid normal, which is the direction a
level instrument defines. This is the geometric (airless) topocentric position.

# 12. Atmospheric refraction

The atmosphere bends light downward, so a body appears higher than its
geometric altitude. The effect is about half a degree at the horizon and falls
to about 1′ at 45°.

**As implemented.** Given a geometric altitude h<sub>g</sub> (degrees),
pressure P (mbar) and temperature T<sub>C</sub> (°C):

1. **Pressure.** When `Atmosphere::pressure_mbar` is unset, the standard
   1010 mbar is scaled to the observer's elevation h<sub>e</sub> (metres) with
   the International Standard Atmosphere:
   P = 1010 (1 − 2.25577 × 10⁻⁵ h<sub>e</sub>)<sup>5.25588</sup>, e.g. 792 mbar
   at 2,000 m. A pressure given by the caller is used as is.
2. The standard-atmosphere refraction is scaled by

$$
k = \frac{P}{1010}\cdot\frac{283}{273 + T_C}.
$$

3. The Saemundsson (1986) expression (Meeus 16.4) gives the refraction as a
   function of the true (geometric) altitude; the constant 0.0019279′ makes it
   exactly 0 at the zenith:

$$
R(h_g) = k \left( \frac{1.02'}{\tan\!\left(h_g + \dfrac{10.3^\circ}{h_g + 5.11^\circ}\right)} + 0.0019279' \right),
\qquad h_a = h_g + R(h_g).
$$

   It is evaluated once, directly; no iteration is involved.
4. **Below the horizon.** The formula is applied down to h<sub>g</sub> = −2°,
   where it gives 44.54′. Below that the refraction fades linearly to 0 at
   −4°: R(h<sub>g</sub>) = R(−2°) · (h<sub>g</sub> + 4°)/2°. The apparent
   altitude is therefore continuous and increasing everywhere, so every target
   altitude is reachable by `events::crossing`, and altitudes of −4° and lower
   (all twilights) stay geometric.

`Atmosphere::refraction = false` returns the geometric altitude.

With the default atmosphere (1010 mbar, 10 °C):

| Geometric altitude | Refraction |
|---|---|
| −3° | 22.27′ (fade) |
| −2° | 44.54′ |
| 0° | 28.98′ |
| 5° | 9.68′ |
| 10° | 5.41′ |
| 20° | 2.74′ |
| 45° | 1.015′ |
| 90° | 0 |

An apparent altitude of 0° corresponds to 34.43′ of refraction, in agreement
with the standard 34′ horizon refraction used by almanacs.

Refraction does not change the azimuth.
