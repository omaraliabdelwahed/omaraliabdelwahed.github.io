---
title: Floating Sun-Tracking Solar Panel
summary: A solar panel that floats, follows the sun and can be checked over Wi-Fi. Designed as off-grid power for fishermen in a coastal village in Sri Lanka.
type: university
group: mechatronics
status: Completed
categories: [Mechanical Design, Mechatronics, CAD, FEA]
tools: [SolidWorks, Arduino MKR WiFi 1010, Arduino IoT Cloud, TinkerCAD, 3D printing (PLA)]
completed: "April 2025"
course: "MECH 3401, Engineering Design"
team: "Team of 5"
myContribution:
  - Built the functional structure diagram used to compare concepts.
  - Did the design calculations (battery sizing, buoyancy, stability, structural loads) with one teammate.
  - Helped build and test the prototype, and worked on keeping the base and frustum stable.
  - Wrote the project reflection and helped finish the report.
teamContribution:
  - Float design, CAD of the U-shaped holder and shaft, Arduino code and wiring, stakeholder research.
cover: ./prototype.jpg
coverAlt: Final prototype with the solar panel on a two-axis mount above a black floating base
writeupPending: false
downloads: []
featured: true
order: 3
---

## The idea

Fishermen in Weligama, Sri Lanka, burn diesel to keep their phones, GPS and radios charged. We built a solar panel that floats, follows the sun, and reports back over Wi-Fi.

![Final CAD assembly: panel on a two-axis mount, central frustum, and a base sitting on rows of spherical floats](./cad-render.jpg)

## How it works

Four light sensors tell an Arduino which side is brighter, and two servos turn the panel toward it. The panel charges a lithium-ion battery, and a tablet dashboard shows live readings. Everything sits on a base of hollow 3D-printed floats.

## My part

I did the design calculations with one teammate:

| Check | Result |
|---|---|
| Daily energy use | ~54.4 Wh/day |
| Battery size | ~17.6 Ah at 3.7 V (with 20% margin) |
| Buoyancy | ~49.6 N from 9 floats vs ~11.2 N of weight |
| Wind load | ~7.1 N at 8 m/s |
| Base plate bending | factor of safety ~28 |

We also ran static and thermal studies in SolidWorks. A 5 N side load (a wave) barely moved it, and there were no hot spots at 35 °C.

![Static study with a lateral 5 N load on the fixed float base](./fea-side-load.jpg)

## Building it

The real build didn't match the CAD. A round shaft couldn't hold the panel, so we switched to a triangular bracket. The base didn't fit the printer, so we shrank it. The resistor values from simulation didn't work, so we tested until 1 kΩ did.

![Float test in a water tank](./float-test.jpg)

![Bench testing the assembled prototype with the IoT dashboard on a tablet](./bench-test.jpg)

## How it went

The panel charged the battery, the dashboard worked over Wi-Fi, and the structure held. But the servos didn't reliably follow the sensors, and the smaller base rocked too much for rough water. Shrinking it to fit the printer caused that, which taught me to think about how a part will be made from day one.
