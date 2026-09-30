Terms used throughout the Spp documentation.

| Term | Meaning |
|---|---|
| **Aberration (annual)** | The shift in a body's apparent direction caused by the Earth's orbital velocity: up to 20.5″ for the Sun. |
| **Aberration (diurnal)** | The same effect from the observer's velocity due to the Earth's rotation: at most 0.32″. |
| **Altitude** | Angle above the horizon. **Apparent** altitude includes refraction; **geometric** altitude does not. |
| **Apparent position** | Where a body appears: corrected for aberration and nutation, referred to the true equator and equinox of date. |
| **Astronomical twilight** | The Sun's center between 12° and 18° below the horizon. |
| **Azimuth** | Direction along the horizon, measured from North through East (N = 0°, E = 90°, S = 180°, W = 270°). |
| **Chebyshev series** | A polynomial approximation over an interval; Spp caches the ephemeris as Chebyshev fits over 16-day segments. |
| **Civil twilight** | The Sun's center between the horizon and 6° below it. |
| **Culmination** | The highest (upper) or lowest (lower) point of a body's daily path; for the Sun, the upper culmination is the transit. |
| **Declination (δ)** | Angle north or south of the celestial equator. |
| **DUT1** | UT1 − UTC in seconds, kept within ±0.9 s by leap seconds; published by the IERS. |
| **ΔT (Delta T)** | TT − UT1 in seconds: about 69 s today, hours in antiquity. |
| **Ecliptic** | The plane of the Earth's orbit; ecliptic coordinates are longitude λ and latitude β. |
| **Ecliptic of date** | The ecliptic at the instant considered, as opposed to a fixed epoch such as J2000. |
| **Equation of the equinoxes** | Δψ cos ε: the difference between apparent and mean sidereal time. |
| **Equation of time** | Apparent solar time minus mean solar time: between about −14 and +16 minutes over the year. |
| **Equinox** | The direction where the equator crosses the ecliptic, origin of right ascension and ecliptic longitude; also the two dates when the Sun is there. |
| **FK5** | The reference frame of the fifth Fundamental Catalogue, in which the IAU 1982 sidereal time is defined. |
| **GAST** | Greenwich apparent sidereal time: GMST plus the equation of the equinoxes. |
| **Geocentric** | As seen from the Earth's center. |
| **GMST** | Greenwich mean sidereal time: the Earth's rotation angle relative to the mean equinox. |
| **Hour angle (H)** | Local sidereal time minus right ascension; positive west of the meridian. Zero at transit. |
| **IERS** | International Earth Rotation and Reference Systems Service: publishes leap seconds (Bulletin C) and DUT1 (Bulletin A). |
| **J2000.0** | The epoch 2000-01-01 12:00 TT (JD 2451545.0). |
| **Julian Date (JD)** | A continuous count of days from 4713 BC January 1, 12:00. Spp stores it split into an integer day and a fraction. |
| **Leap second** | A second inserted into UTC to keep it within 0.9 s of UT1. |
| **LST** | Local (apparent) sidereal time: GAST plus the observer's longitude. |
| **Nautical twilight** | The Sun's center between 6° and 12° below the horizon. |
| **Nutation** | The short-period wobble of the Earth's axis: Δψ in longitude (up to ~17″) and Δε in obliquity (~9″). |
| **Obliquity (ε)** | The angle between the equator and the ecliptic: about 23.44°. **Mean** obliquity ε₀ excludes nutation; **true** obliquity ε = ε₀ + Δε. |
| **Parallax** | The difference between the geocentric and topocentric direction: up to 8.8″ for the Sun. |
| **Polar day / polar night** | A day when the Sun never sets / never rises. |
| **Radius vector (R)** | The Earth–Sun distance in astronomical units. |
| **Refraction** | The bending of light by the atmosphere, which raises apparent altitudes: about 34′ at the horizon. |
| **Right ascension (α)** | Angle along the celestial equator eastward from the equinox; in degrees (`ra_deg`) or hours (`ra_hours()`). |
| **Semidiameter** | The Sun's apparent radius: 959.63″/R, 15.73′–16.27′ over the year. |
| **Topocentric** | As seen from the observer's position on the Earth's surface. |
| **Transit** | The instant the Sun crosses the local meridian (hour angle zero): local solar noon. |
| **TT** | Terrestrial Time: uniform time used for the ephemeris; TT = TAI + 32.184 s. |
| **TAI** | International Atomic Time. |
| **Upper limb** | The top edge of the solar disk; sunrise and sunset are defined by it touching the horizon. |
| **UT1** | Universal Time tied to the Earth's actual rotation. |
| **UTC** | Coordinated Universal Time: civil time, atomic seconds plus leap seconds. |
| **VSOP87D** | Bretagnon and Francou's planetary theory, version D: heliocentric coordinates referred to the ecliptic and equinox of date. Spp uses the complete Earth series. |
| **WGS84** | The World Geodetic System 1984 ellipsoid: the Earth's shape used for the observer's position. |
