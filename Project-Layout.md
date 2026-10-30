```
Seasonal++/
├── CMakeLists.txt, CMakePresets.json
├── README.md, LICENSE
├── .editorconfig, .gitattributes, .gitignore
├── cmake/
│   ├── SppFlags.cmake            compiler flags and floating-point policy
│   └── SppConfig.cmake.in        CMake package template (find_package(Spp))
├── data/VSOP87D.ear              VSOP87D Earth series (source data)
├── tools/
│   ├── vsop_gen.cpp              .ear → exact C++ tables, run at build time
│   ├── cache_check.cpp           cache accuracy against extended precision
│   ├── bench.cpp                 benchmark
│   └── figures.cpp               renders the README figures (SVG)
├── docs/images/                  README figures
├── capi/
│   ├── spp_c.cpp                 the C interface (spp.dll / spp_capi.so)
│   ├── spp_capi_test.c           its test, in C
│   └── spp_capi_test_cases.inc   reference solar days for the test
├── include/spp/
│   ├── spp.hpp                   umbrella header
│   ├── spp_c.h                   C interface
│   ├── core/                     Time, Instant, calendar, angles, constants, types
│   ├── sun.hpp  earth.hpp  sky.hpp  events.hpp
│   └── model/                    vsop87d, iau1980, laskar, meeus, espenak_meeus, saemundsson
├── src/
│   ├── core/  model/             implementations
│   ├── sun.cpp  earth.cpp  sky.cpp  events.cpp
│   └── earth_state.{hpp,cpp}     Chebyshev earth-state cache
└── apps/
    ├── spp/main.cpp              command-line tool (demonstration front end)
    ├── spiral/main.cpp           sunrise/sunset azimuth spirals (OpenGL)
    └── common/                   helpers shared by the viewer and the figures
```
