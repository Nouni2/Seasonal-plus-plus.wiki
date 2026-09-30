Earth orientation: nutation, obliquity, ΔT and sidereal time. Namespace `spp::earth`, header
`spp/earth.hpp`.

| Function | Returns |
|---|---|
| [`nutation`](#nutation) | Δψ, Δε, mean and true obliquity ([`Nutation`](#nutation-struct)) |
| [`mean_obliquity_deg`](#mean_obliquity_deg) | ε₀ |
| [`delta_t`](#delta_t) | ΔT = TT − UT1 |
| [`gmst_deg`](#gmst_deg) | Greenwich mean sidereal time |
| [`equation_of_equinoxes_deg`](#equation_of_equinoxes_deg) | Δψ cos ε |
| [`gast_deg`](#gast_deg) | Greenwich apparent sidereal time |
| [`lst_deg`](#lst_deg) | Local apparent sidereal time |

## Nutation (struct)

```cpp
struct Nutation {
    double dpsi_deg;             // Δψ, nutation in longitude
    double deps_deg;             // Δε, nutation in obliquity
    double mean_obliquity_deg;   // ε₀
    double true_obliquity_deg;   // ε = ε₀ + Δε
};
```

## nutation

```cpp
Nutation nutation(Instant<TT> t);
```

Nutation from the full IAU 1980 series (106 terms), served from the ephemeris cache, and the mean
obliquity from Laskar (1986).

```cpp
const auto n = spp::earth::nutation(spp::Time::from_utc(2026, 3, 20, 14, 46, 0.0).tt());
// n.dpsi_deg * 3600 = 6.2158"   n.deps_deg * 3600 = 9.1308"
// n.mean_obliquity_deg = 23.43588246   n.true_obliquity_deg = 23.43841879
```

Theory: [Solar position §5–6](Solar-Position#5-nutation).

## mean_obliquity_deg

```cpp
double mean_obliquity_deg(Instant<TT> t);
```

The mean obliquity of the ecliptic ε₀ (Laskar 1986, valid for ±10,000 years around J2000). At J2000.0
it is 23° 26′ 21.448″.

## delta_t

```cpp
double delta_t(const Time& t);
```

ΔT = TT − UT1 in seconds at the instant; the same as `t.delta_t()`.

## gmst_deg

```cpp
double gmst_deg(Instant<UT1> t);
```

Greenwich mean sidereal time in degrees, [0, 360): the IAU 1982 expression (Meeus 12.4), evaluated
in split precision so the result is within 2e-7″ of the exact formula at any date.

Theory: [Sidereal time](Sidereal-Time).

## equation_of_equinoxes_deg

```cpp
double equation_of_equinoxes_deg(const Nutation& n);
```

Δψ cos ε in degrees: the difference between apparent and mean sidereal time. The 1994 complementary
terms (below 0.003″) are not included.

## gast_deg

```cpp
double gast_deg(Instant<UT1> t, const Nutation& n);
double gast_deg(const Time& t);   // computes the nutation at t.tt()
```

Greenwich apparent sidereal time, degrees in [0, 360): GMST + equation of the equinoxes.

## lst_deg

```cpp
double lst_deg(Instant<UT1> t, const Nutation& n, double lon_east_deg);
double lst_deg(const Time& t, double lon_east_deg);
```

Local apparent sidereal time in degrees, [0, 360), for a longitude **positive East**. The hour angle of
a body is `lst − ra`, positive west of the meridian.

Pass the same `Nutation` you used for `sun::apparent`, so the apparent place and the sidereal time are
consistent; the `Time` overload computes it for you.
