This page takes you from nothing to a working program that prints sunrise and sunset and the
Sun's position for a place. It takes about five minutes.

## What you need

- A C++20 compiler. Spp is developed with GCC 15 (MSYS2 UCRT64 on Windows); the examples in this wiki
  use `std::println`, which needs C++23.
- CMake 3.28 or later, and Ninja.

## 1. Get Spp

Choose one of three ways.

**A. The release package (quickest).** Download `spp-1.0.0-windows-x86_64.zip` from the
[Releases](http://gitea.nas/nouni/Seasonal-plus-plus/releases) page and extract it anywhere, for example `D:\libs\spp-1.0.0`. It
contains:

| Folder | Contents |
|---|---|
| `include/spp/` | The public headers |
| `lib/` | `libspp.a` (Release) and `libsppd.a` (Debug) |
| `lib/cmake/Spp/` | The CMake package, for `find_package(Spp)` |
| `bin/` | The `spp` command-line tool and the runtime DLLs it needs |
| `share/licenses/Spp/` | The license |

**B. Build and install from source.** From a clone of the repository:

```powershell
cmake --preset release; cmake --build --preset release; cmake --install build/release
cmake --preset debug;   cmake --build --preset debug;   cmake --install build/debug
```

This installs into `install\` at the root of the clone, with the same layout as the package.

**C. Build it inside your project.** Add the source tree with `add_subdirectory` and link
`spp::spp`; only the library is built. See [Building](Building#using-spp-from-another-project).

## 2. Write the program

Create a folder with two files.

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.28)
project(sunrise LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)            # Spp needs C++20; std::println needs C++23
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Spp 1.0 CONFIG REQUIRED)

add_executable(sunrise main.cpp)
target_link_libraries(sunrise PRIVATE spp::spp)
if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    target_link_libraries(sunrise PRIVATE stdc++exp)   # std::print with GCC
endif()
```

`main.cpp`:

```cpp
#include <print>
#include "spp/spp.hpp"

int main() {
    const spp::Observer paris{48.8566, 2.3522, 35.0};   // latitude, longitude (East +), elevation in metres

    // Sunrise, transit and sunset for a date, in UTC.
    const auto day = spp::events::day({2026, 9, 30}, paris);
    if (day.rise && day.set)
        std::println("sunrise {}  transit {}  sunset {}  ({:.2f} h of daylight)", day.rise->iso_utc(),
                     day.transit.iso_utc(), day.set->iso_utc(), day.duration_hours);

    // Where the Sun is at a given instant.
    const auto t = spp::Time::from_utc(2026, 9, 30, 12, 0, 0.0);
    const auto sky = spp::sun::horizontal(t, paris);
    std::println("at {}: altitude {:.3f} deg, azimuth {:.3f} deg", t.iso_utc(), sky.alt_deg, sky.az_deg);
}
```

## 3. Build and run

Point `CMAKE_PREFIX_PATH` at the folder that contains `include\` and `lib\` (the extracted package, or
the `install\` folder of option B):

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="D:\libs\spp-1.0.0"
cmake --build build
.\build\sunrise
```

Output:

```text
sunrise 2026-09-30T05:48:09Z  transit 2026-09-30T11:40:35Z  sunset 2026-09-30T17:32:08Z  (11.73 h of daylight)
at 2026-09-30T12:00:00Z: altitude 38.075 deg, azimuth 186.165 deg
```

With option C, drop `find_package` and add `add_subdirectory(<path to Spp> spp)` before
`target_link_libraries`.

## 4. What the program did

- **`spp::Observer paris{48.8566, 2.3522, 35.0}`** is a place: geodetic latitude (positive North),
  longitude (positive **East**), and height above the WGS84 ellipsoid in metres.
- **`spp::events::day(date, observer)`** returns a `Day`: the local solar transit, the sunrise and
  sunset (each a `std::optional`, because near the poles either can be missing), the day length and
  the day type (normal, polar day, polar night).
- **`spp::Time`** is an instant. Spp works in **UTC**: `from_utc` takes UTC, and `iso_utc()` prints UTC
  (`Z`). Convert to local time yourself; see the [FAQ](FAQ#how-do-i-get-local-time).
- **`spp::sun::horizontal(t, observer)`** gives what an observer sees: altitude above the horizon
  (with atmospheric refraction) and azimuth, measured from North through East.

Everything else Spp needs (DUT1, ΔT, atmospheric pressure at the observer's elevation) is estimated
with sensible defaults, and can be supplied when you know better.

> **Known issue.** In 1.0.0, sunrise comes about 13–43 s early and sunset as much late at ordinary
> latitudes (BUG-09). See [Known issues](Known-Issues).

## Next steps

- [Cookbook](Cookbook): worked recipes (twilight, tables, custom altitudes, many observers, threads…)
- API reference: [Time and types](API-Time-and-Types), [Sun](API-Sun), [Earth](API-Earth),
  [Sky](API-Sky), [Events](API-Events), [Models](API-Models)
- [Conventions](Conventions): units, signs and time scales
- [FAQ](FAQ)
