- **The Sun only.** Moon and planets are not implemented. The `spp::model`
  layout is designed to take them, e.g. further VSOP87 bodies.
- **Nutation.** The IAU 1980 theory, even in full, differs from modern
  nutation by a few hundredths of an arcsecond. IAU 2000A/B would be the
  upgrade path.
- **Frame.** Positions are referred to the FK5 equator and equinox of date
  (VSOP87D rotated to FK5, §4). There is no ICRS/GCRS pipeline,
  precession-nutation matrix model or CIO-based sidereal time.
- **Sidereal time** omits the 1994 complementary terms of the equation of the
  equinoxes (below 0.003″).
- **Polar motion** is not applied: the observer's coordinates are taken as
  given, which differs from the true terrestrial frame by up to about 0.5″
  (15 m), about 0.03 s in rotation. It needs IERS data, which the API has no
  input for.
- **ΔT** always comes from the built-in model; the API has no way to supply
  another value. It only affects TT outside 1972 to 2027-06-28, where TT is
  exact. Past the observed table it is a prediction whose error grows with
  time ([§2.6](Time-and-Delta-T#26-δt)). **DUT1** can be supplied per call; otherwise it is
  estimated from 1972 on and taken as 0 before.
- **Leap-second table** is known up to 2027-06-28 (IERS Bulletin C 72). A
  later leap second, if any, needs the table updated in `src/core/time.cpp`.
- **Refraction** is a standard-atmosphere model. Between −2° and −4° geometric
  altitude it is a linear fade, not physics, and real horizon refraction varies
  from night to night. Temperature is not scaled with elevation.
- **Day classification** samples the altitude 12 h before and after transit
  instead of finding the exact lower culminations ([§13.2](Events#132-one-day)).
- **Rise/set with a raised horizon** (mountains, observer height above
  terrain) is not modelled: elevation sets the parallax and the default
  pressure, but the dip of the horizon is not applied. A crossing of the
  dipped horizon can be solved directly with `events::upper_limb_crossing` and the
  target altitude `-dip_deg`.
- **Compilers.** Developed and tested with GCC 15 only. The Clang and MSVC
  flags in `cmake/SppFlags.cmake` are untested.
