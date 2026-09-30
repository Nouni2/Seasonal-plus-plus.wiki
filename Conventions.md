| Quantity | Convention |
|---|---|
| Angles | Degrees unless the name says otherwise (`_rad`, `_arcsec`, `ra_hours()`) |
| Longitude | Positive East, −180 … +180 |
| Latitude | Geodetic, positive North |
| Azimuth | From North, increasing East (N = 0°, E = 90°, S = 180°, W = 270°) |
| Hour angle | Positive West of the meridian |
| Right ascension | Degrees in `ra_deg`; hours via `ra_hours()` |
| Elevation | Metres, applied on the WGS84 ellipsoid |
| Distance | Astronomical units |

## Time

- **Julian Dates** are stored split into an integer day and a fraction in
  [0, 1), where fraction 0 is noon ([§2.1](Time-and-Delta-T#21-julian-dates-and-split-storage)).
- **UTC** is the input and output scale. **UT1** = UTC + DUT1 drives Earth
  rotation (sidereal time). **TT** drives the ephemeris; from 1972 it is exact,
  TT = UTC + 32.184 s + (TAI − UTC) from the leap-second table.
- **DUT1** is estimated when not given (typically within a few hundredths of a
  second from 1972 on; [§2.5](Time-and-Delta-T#25-time-scales)). Pass the IERS value for the
  best hour angles.
- **Calendar.** The Julian calendar is used before 1582-10-15 and the Gregorian
  from that date on. Years use astronomical numbering: 1 BC is year 0, 2 BC is
  year −1.

## Events

> **Known issue (BUG-09, S1).** As implemented, sunrise and sunset refract the Sun's *center* and require it to be one semidiameter below the horizon. The upper limb then still sits about 2.75′ below the horizon by Spp's own refraction model, so sunrise comes ~13–43 s early and sunset as much late (0°–60° latitude). Workaround and details: [Known issues](Known-Issues).

- **Sunrise and sunset** are the instants the upper limb touches the horizon:
  the apparent (refracted) altitude of the Sun's center equals minus its
  semidiameter, 959.63″/R (15.73′–16.27′ over the year). See
  [§13.1](Events#131-definitions) for how this relates to the usual −0.8333° almanac
  convention.
- **Transit** is the instant the hour angle of the apparent Sun is zero.
- **`events::day(date, …)`** searches around local solar noon of `date`, taken
  as 12:00 − longitude/15 h UTC. Rise and set are searched within 12 h either
  side of that transit, so they can fall on the neighbouring UTC date.
- **Day type** is decided from the altitudes at transit and 12 h before and
  after it. Next to polar day, a normal day can have a sunset but no sunrise
  (or the reverse) ([§13.2](Events#132-one-day)).
