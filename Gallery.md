Every figure in this README is computed by the library and drawn by
`spp_figures` (see [Accuracy tools](Validation-Tools)).

**Daylight and twilight through the year in Paris.** Every boundary is an event
solved by `spp::events`: sunrise and sunset, then civil (−6°), nautical (−12°)
and astronomical (−18°) twilight. Around the June solstice astronomical
twilight lasts all night, because at 48.86° N the Sun never gets 18° below the
horizon.

![Daylight and twilight through the year in Paris, computed with Spp](https://github.com/Nouni2/Seasonal-plus-plus/raw/branch/main/docs/images/daylight.svg)

**Day length through the year, from the equator to 80° N.** The curves meet
just above 12 h, a few days before the March equinox and after the September
one: refraction and the Sun's radius make the day at the equinox slightly
longer than 12 h (12.12 h at the equator, 12.17 h in Paris on 20 March).
Above the Arctic Circle the curves reach the polar day (24 h) and polar night
(0 h) plateaus.

![Day length through the year by latitude](https://github.com/Nouni2/Seasonal-plus-plus/raw/branch/main/docs/images/day_length.svg)

**The Sun's path across the sky over Paris** at the June solstice, the March
equinox and the December solstice. On these dates solar noon falls a few
minutes before 12:00 UTC (11:52, 11:58 and 11:49): Paris lies 2.35° east of
Greenwich, 9 minutes of time, and the equation of time adds or removes a few
more.

![The Sun's path across the sky over Paris](https://github.com/Nouni2/Seasonal-plus-plus/raw/branch/main/docs/images/sun_paths.svg)

**The analemma.** The Sun photographed at the same clock time every day traces
a figure eight. The vertical extent is the change in declination over the year;
the horizontal swing is the equation of time, from the eccentricity of the
Earth's orbit and the tilt of its axis.

![The analemma seen from Greenwich](https://github.com/Nouni2/Seasonal-plus-plus/raw/branch/main/docs/images/analemma.svg)

**Where the Sun rises and sets.** The azimuth of sunrise and sunset over the
year as spirals, the same view as the interactive `spp_spiral` viewer. In
Paris, sunrise swings between 51.5° (northeast, June) and 125.9° (southeast,
December), and sunset between 234.1° and 308.5°.

![Sunrise and sunset azimuth spirals](https://github.com/Nouni2/Seasonal-plus-plus/raw/branch/main/docs/images/spirals.svg)
