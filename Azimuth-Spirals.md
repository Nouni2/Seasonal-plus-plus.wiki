`spp_spiral` plots where the Sun rises and sets over a whole year, as two 3D
spirals in cylindrical coordinates. It is a separate program built directly on
the library. It computes the Sun's azimuth at each sunrise and sunset with the
public API, which the `spp` executable does not print.

```
spp_spiral YEAR LAT LON [ELEV]
```

![Sunrise and sunset azimuth spirals for Paris](https://github.com/Nouni2/Seasonal-plus-plus/raw/branch/main/docs/images/spirals.svg)

It opens two windows, **sunrise** and **sunset**. In each one, every day of
the year is a point:

| Coordinate | Meaning |
|---|---|
| Angle | Azimuth of the Sun at the event: 0° = North (red), 90° = East |
| Height | Day of the year: 1 January at the bottom, 31 December at the top |
| Radius | 1 (no meaning) |

- **Points** are colored by season: blue around January, orange around July.
- **Guides:** faint rings mark the 1st of each month, and N/E/S/W letters mark
  both ends of the cylinder.
- **Gaps:** days without the event, such as polar day or polar night, leave a
  gap in the spiral.
- **Console summary:** before the windows open, the program prints the azimuth
  range of each event and the dates where the extremes occur.

| Control | Action |
|---|---|
| Left drag | Orbit |
| Mouse wheel | Zoom |
| `T` | View from above (North up, East right) |
| `R` | Reset the view |
| `Esc` | Close the window |

How each azimuth is computed:

1. `events::day` gives the sunrise and sunset instants.
2. At each instant, `sun::horizontal` gives the Sun's topocentric azimuth: the
   apparent place, sidereal time, parallax and horizontal coordinates, with the
   same nutation throughout.

Refraction changes only the altitude, not the azimuth.
