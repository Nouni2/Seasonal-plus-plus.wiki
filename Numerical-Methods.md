## Chebyshev earth state

Evaluating VSOP87D (2,425 cosines) and the nutation series (106 sines and
cosines, 5 arguments) dominates the cost of a solar position. All five
quantities, L, B, R, Δψ and Δε, are smooth functions of time, so Spp replaces
them with Chebyshev interpolants over short segments.

**Segments.** Time is divided into 16-day segments aligned on J2000.0: segment
k covers days [16k, 16k + 16) from JD 2451545. For an instant (d, f), the
segment is k = ⌊(d − 2451545)/16⌋, taken from the integer day alone since
f ∈ [0, 1). The local coordinate is formed from the split time:

$$
x = \frac{2}{16}\big((d - 2451545 - 16k) + f\big) - 1 \in [-1, 1).
$$

**Fit.** Each segment is built on first use from N + 1 = 25 direct
evaluations at the Chebyshev nodes

$$
x_j = \cos\frac{\pi (j + \tfrac12)}{N + 1},\qquad j = 0,\dots,N,
$$

and each quantity's degree-N (N = 24) interpolant has coefficients

$$
c_m = \frac{2}{N + 1}\sum_{j=0}^{N} g(x_j)\cos\frac{\pi m (j + \tfrac12)}{N + 1},\qquad c_0 \leftarrow \tfrac12 c_0 ,
$$

so that $g(x) \approx \sum_{m=0}^{N} c_m T_m(x)$.

**Offset.** Each quantity is fitted as the residual g = X − X<sub>mid</sub>
from its value at the middle node. VSOP87D longitude reaches about
2 × 10⁴ rad, and fitting it directly would cost about 10 bits of precision
to rounding in the coefficients. L advances about 0.28 rad over a segment, so
the residual from the middle node is at most about 0.14 rad. The offset is
added back as the last operation, with a single rounding.

**Evaluation.** Clenshaw's recurrence, run for the five quantities in the
same loop so that their independent dependency chains overlap:

$$
b_{N+1} = b_{N+2} = 0,\quad b_m = 2x\,b_{m+1} - b_{m+2} + c_m\ (m = N,\dots,1),\quad
g(x) = x\,b_1 - b_2 + c_0 .
$$

**Why degree 24 over 16 days is enough.** For a single term cos(ω t) over a
segment of half-length h, the Chebyshev coefficients decay like the Bessel
functions J<sub>m</sub>(ωh), which fall off faster than exponentially once
m > ωh. Taking the worst cases for h = 8 days:

- The fastest VSOP87D Earth term (period 7.0 days, amplitude ≤ 10⁻⁸ rad) has
  ωh ≈ 7.2. Its coefficient beyond degree 24 is of order 10⁻¹⁹ rad.
- Terms above 10⁻⁸ rad have periods of at least 9.4 days (ωh ≤ 5.4) and
  decay even faster.
- The fastest nutation term (4.68 days, 0.0001″) has ωh ≈ 10.7; its
  coefficient beyond degree 24 is of order 10⁻¹¹″.

The measured error confirms it (see [Accuracy](Accuracy)). The fit is exactly
as close to the true series as direct double-precision evaluation, and the
closer of the two varies at random. Longer segments (32 days) were measured to
start adding error in B.

**Cache.** Segments are kept in a 64-slot direct-mapped table, slot
k mod 64, of 1,048 bytes each (67 KB), declared `thread_local`. That covers
1,024 consecutive days (about 2.8 years) without eviction. The pipeline
requests the state of the same instant twice (for nutation, then for the
Sun), so the most recent instant is also memoized.

## Other optimizations

- **Split GMST** removes the 10⁸° intermediate exactly
  ([§9](Sidereal-Time)).
- **Horner form** for the obliquity polynomial, instead of ten `pow` calls
  ([§6](Solar-Position#6-obliquity-of-the-ecliptic)).
- **Direct inversion** λ = L + 180°, β = −B instead of a round trip through
  rectangular coordinates ([§4](Solar-Position#4-geometric-geocentric-sun)).
- **Shared nutation.** Δψ and ε are computed once per instant and used for
  both the apparent place and the equation of the equinoxes.
- **Solver.** The analytic first guess brackets each crossing within minutes,
  and the superlinear refinement converges to 1 µs ([§13.4](Events#134-crossings)).

None of these changes a result by more than double-precision rounding; the
split GMST is more accurate than the direct form.
