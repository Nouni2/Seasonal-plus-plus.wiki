## 2.1 Julian Dates and split storage

The Julian Date (JD) counts days continuously from 4713 BC January 1, 12:00
(Julian proleptic calendar). A JD near the present is about 2.46 × 10⁶; stored
in one `double`, which lies in [2²¹, 2²²), the spacing between adjacent values
would be 2⁻³¹ day ≈ 40 µs (a rounding error of up to 2⁻³² day ≈ 20 µs).

Spp stores every instant as an integer day plus a fraction:

$$
\mathrm{JD} = d + f,\qquad d \in \mathbb{Z},\quad f \in [0, 1),
$$

where f = 0 is 12:00. The fraction's resolution is at most 2⁻⁵³ day ≈ 10 ps,
whatever the date.

Construction, and every offset (DUT1, TT − UTC), normalizes (d, f):

1. k = ⌊f⌋; d ← d + k; f ← f − k.
2. If f rounded up to exactly 1 (e.g. f = −10⁻¹⁷ gives 1 − 10⁻¹⁷ = 1.0 in
   double): d ← d + 1; f ← 0. So f ∈ [0, 1) always holds.

`Time::shifted(days)` moves ⌊days⌋ into d and adds only the remainder to f,
so a shift of any size keeps the full resolution of f.

Differences are formed from the split parts, e.g. days since J2000.0:

$$
D = (d - 2451545) + f .
$$

The integer subtraction is exact, so D carries the full precision of f.

## 2.2 Civil date to Julian Date

Meeus, Algorithm 7.1, returning the integer JD of the date's noon.

Given year Y, month M (1–12), day D, and time of day h:m:s:

1. If M ≤ 2: Y ← Y − 1, M ← M + 12. January and February are counted as months
   13 and 14 of the previous year, so the leap day falls at the end of the
   counting year.
2. If the date is on or after 1582-10-15 (Gregorian calendar):
   A = ⌊Y/100⌋, B = 2 − A + ⌊A/4⌋. Before that date (Julian calendar), B = 0.
   B is the accumulated difference between the two calendars' leap-year rules.
3. Integer JD at noon:

$$
d = \lfloor 365.25\,(Y + 4716) \rfloor + \lfloor 30.6001\,(M + 1) \rfloor + D + B - 1524 .
$$

4. Fraction: f = h/24 + m/1440 + s/86400 − 0.5, then normalized
   ([§2.1](#21-julian-dates-and-split-storage)).

The term ⌊30.6001 (M + 1)⌋ reproduces the cumulative month lengths of the
March-based year. The factor 30.6001 instead of 30.6 guards against 30.6 × k
landing just below an integer in floating point. The Gregorian test uses the
date as given, before the month shift.

## 2.3 Julian Date to civil date

Meeus, Chapter 7, inverse. From (d, f), with every ⌊ ⌋ a true floor (not a
truncation), so negative Julian Days, before 4713 BC, convert correctly too:

1. g = f + 0.5; Z = d + ⌊g⌋; F = g − ⌊g⌋. This moves the day boundary to
   civil midnight.
2. If Z < 2299161 (1582-10-15): A = Z. Otherwise
   α = ⌊(Z − 1867216.25)/36524.25⌋ and A = Z + 1 + α − ⌊α/4⌋.
3. B = A + 1524, C = ⌊(B − 122.1)/365.25⌋, D = ⌊365.25 C⌋,
   E = ⌊(B − D)/30.6001⌋.
4. Day with fraction: B − D − ⌊30.6001 E⌋ + F. The integer part is the day of
   the month, and the remainder the fraction of the civil day.
5. Month = E − 1 if E < 14, else E − 13. Year = C − 4716 if month > 2, else
   C − 4715.

The time of day is split from s = fraction × 86400 as hour = ⌊s/3600⌋,
minute = ⌊(s mod 3600)/60⌋ and second = s − 3600·hour − 60·minute. Floor
division and modulo are derived from `fmod`, so they stay consistent with each
other at exact multiples.

`iso_utc()` rounds to the nearest second by adding 0.5 s to the JD fraction
before converting, so a time such as 23:59:59.7 correctly rolls over to the
next date.

## 2.4 Epochs

J2000.0 is JD 2451545.0 TT (2000-01-01 12:00 TT). The time arguments of the
theories are

$$
T = \frac{\mathrm{JD} - 2451545}{36525}\ \text{(Julian centuries)},\qquad
t = \frac{T}{10}\ \text{(Julian millennia)},
$$

computed from the split form as T = D / 36525, with D from
[§2.1](#21-julian-dates-and-split-storage). Unless noted, T is on the TT scale.

## 2.5 Time scales

| Scale | Definition in Spp | Drives |
|---|---|---|
| UTC | Input and output | Civil time |
| UT1 | UTC + DUT1 | Earth rotation (§9) |
| TT | UTC + (TT − UTC), below | Ephemeris, nutation, obliquity (§3–§8) |

**TT − UTC** depends on the era:

| Era | TT − UTC | DUT1 when not given |
|---|---|---|
| Before 1972-01-01 | DUT1 + ΔT (model, §2.6) | 0: UTC is taken as UT1 |
| 1972-01-01 to 2027-06-28 | 32.184 s + (TAI − UTC), exact | (TT − UTC) − ΔT, clamped to ±0.9 s |
| After 2027-06-28 | DUT1 + ΔT (model) | The value on 2027-06-28, held |

- **TAI − UTC** comes from the IERS leap-second table (28 steps, from 10 s on
  1972-01-01 to 37 s on 2017-01-01), which IERS Bulletin C 72 (July 2026)
  extends without change to 2027-06-28. `tai_minus_utc()` exposes it.
- **Estimated DUT1** follows from ΔT = TT − UT1 and exact TT: it is only as good
  as the ΔT table. It gives −0.176 s on 2020-01-01 (IERS: −0.177 s), +0.074 s on
  2026-01-30 (Bulletin A: +0.071 s) and +0.324 s on 2000-01-01 (IERS: about
  +0.355 s). The ±0.9 s clamp is the bound the leap-second system maintains.
- **Continuity.** Holding the last DUT1 after the table keeps TT continuous at
  2027-06-28. At 1972-01-01, TT − UTC steps from the model (42.249 s) to the
  exact 42.184 s, a jump of 0.065 s (0.003″ in the Sun's position).
- A DUT1 passed by the caller is used as given; in the exact era it changes
  UT1 but not TT.

In code the conversions add the offset in seconds to the UTC fraction and
renormalize. `Instant<UTC>`, `Instant<UT1>` and `Instant<TT>` are distinct
types, so passing a UTC instant where TT is required does not compile.

Sensitivity to time errors:

- The Sun moves 360°/365.2422 d ≈ 0.0411″ per second of time in longitude, so
  a 1 s error in TT moves the computed Sun by only 0.04″.
- The Earth rotates 15.04″ per second of UT1, so a 1 s error in UT1 shifts
  hour angles, altitudes and azimuths by up to 15″. The estimated DUT1 is
  usually within a few hundredths of a second (under 1″); DUT1 = 0 would allow
  up to 0.9 s (13.5″).

**Leap seconds.** UTC is treated as a uniform scale within each day. A leap
second (23:59:60) has no distinct representation and maps onto 00:00:00 of
the next day.

## 2.6 ΔT

ΔT = TT − UT1 is evaluated at the decimal year

$$
y = 2000 + 100\,T_{\mathrm{UTC}},
$$

counted in Julian years (365.25 days) from 2000-01-01 12:00 UTC. It drifts
from the Gregorian calendar-year fraction by 0.0075 days per year, 7.5 days by
3000 AD, and before 1582 it is offset from the Julian-calendar date by about
13 days. ΔT changes by well under 1 s over such spans, so this is negligible.
The pieces are evaluated in this order; the first one whose range contains y
is used.

**Observed values, 2005 ≤ y < 2026.** Annual values at the start of each year
(IERS/USNO), interpolated linearly between consecutive years. The 2026 value
is 69.184 s − (UT1 − UTC) with UT1 − UTC = +0.07 s from IERS Bulletin A
(January 2026); the earlier values have not been re-checked against their
source.

> **Known issue (BUG-02).** The 2023, 2024 and 2025 values below are low by up to 0.075 s compared with the USNO series (69.2039, 69.1752 and 69.1377 s on 1 January). TT is unaffected (exact from leap seconds), but the *estimated* DUT1 is off by up to 0.075 s (1.1″ of hour angle) from mid-2022 to early 2026. Workaround: pass the IERS DUT1 explicitly. See [Known issues](Known-Issues).

| Year | ΔT (s) | Year | ΔT (s) | Year | ΔT (s) |
|---|---|---|---|---|---|
| 2005 | 64.69 | 2013 | 66.91 | 2021 | 69.36 |
| 2006 | 64.85 | 2014 | 67.28 | 2022 | 69.29 |
| 2007 | 65.15 | 2015 | 67.64 | 2023 | 69.18 |
| 2008 | 65.46 | 2016 | 68.10 | 2024 | 69.10 |
| 2009 | 65.78 | 2017 | 68.59 | 2025 | 69.07 |
| 2010 | 66.07 | 2018 | 68.97 | 2026 | 69.11 |
| 2011 | 66.32 | 2019 | 69.22 | | |
| 2012 | 66.60 | 2020 | 69.36 | | |

**Near future, 2026 ≤ y < 2050.** A bridge from the last observed value that
starts flat, as observed ΔT has been flat or slightly falling since 2021 (the
Earth's rotation has recently sped up, against the long-term trend), and
curves up to the Espenak–Meeus 93 s at 2050 so the next piece stays
continuous. With u = (y − 2026)/24:

$$
\Delta T = 69.11 + (93 - 69.11)\,u^2 .
$$

It gives 69.77 s in 2030 and 77.24 s in 2040. Any value past the observed
table is a prediction; for comparison, the Espenak–Meeus 2005–2050 polynomial
already overestimates 2025 by about 5.4 s (74.47 s against 69.07 s). Until
2027-06-28 the bridge does not affect TT (exact from leap seconds), only the
estimated DUT1 (§2.5).

**Prediction, 2050 ≤ y < 2150.** With u = (y − 1820)/100:

$$
\Delta T = -20 + 32u^2 - 0.5628\,(2150 - y).
$$

**Historical fits (Espenak & Meeus).** With the variable shown:

| Range | Variable | ΔT (s) |
|---|---|---|
| 1986 ≤ y < 2005 | t = y − 2000 | 63.86 + 0.3345t − 0.060374t² + 0.0017275t³ + 0.000651814t⁴ + 0.00002373599t⁵ |
| 1961 ≤ y < 1986 | t = y − 1975 | 45.45 + 1.067t − t²/260 − t³/718 |
| 1941 ≤ y < 1961 | t = y − 1950 | 29.07 + 0.407t − t²/233 + t³/2547 |
| 1920 ≤ y < 1941 | t = y − 1920 | 21.20 + 0.84493t − 0.076100t² + 0.0020936t³ |
| 1900 ≤ y < 1920 | t = y − 1900 | −2.79 + 1.494119t − 0.0598939t² + 0.0061966t³ − 0.000197t⁴ |
| 1860 ≤ y < 1900 | t = y − 1860 | 7.62 + 0.5737t − 0.251754t² + 0.01680668t³ − 0.0004473624t⁴ + t⁵/233174 |
| 1800 ≤ y < 1860 | t = y − 1800 | 13.72 − 0.332447t + 0.0068612t² + 0.0041116t³ − 0.00037436t⁴ + 0.0000121272t⁵ − 0.0000001699t⁶ + 0.000000000875t⁷ |
| 1700 ≤ y < 1800 | t = y − 1700 | 8.83 + 0.1603t − 0.0059285t² + 0.00013336t³ − t⁴/1174000 |
| 1600 ≤ y < 1700 | t = y − 1600 | 120 − 0.9808t − 0.01532t² + t³/7129 |
| 500 ≤ y < 1600 | u = (y − 1000)/100 | 1574.2 − 556.01u + 71.23472u² + 0.319781u³ − 0.8503463u⁴ − 0.005050998u⁵ + 0.0083572073u⁶ |
| −500 ≤ y < 500 | u = y/100 | 10583.6 − 1014.41u + 33.78311u² − 5.952053u³ − 0.1798452u⁴ + 0.022174192u⁵ + 0.0090316521u⁶ |
| y < −500 or y ≥ 2150 | u = (y − 1820)/100 | −20 + 32u² (long-term tidal parabola) |

In the 1800–1860 fit the large terms nearly cancel, and the t⁷ term is
essential: without it the fit diverges by thousands of seconds by 1860.

ΔT itself cannot be overridden through the API; supplying DUT1 fixes UT1, and
from 1972 to 2027-06-28 TT is exact regardless (§2.5).
