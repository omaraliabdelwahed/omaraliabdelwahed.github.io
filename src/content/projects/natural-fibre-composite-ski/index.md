---
title: Natural-Fibre Composite Ski
summary: An all-mountain ski made with flax fibre and a poplar core instead of glass or carbon. I checked it with FEA, a ply-by-ply Tsai-Wu model, lamination theory and hand calculations.
type: university
group: mech-design
status: Completed
categories: [CAD, FEA, Mechanical Design]
tools: [SolidWorks, SolidWorks Simulation, SolidWorks Composites, SOLIDWORKS Visualize, The Laminator, MATLAB]
completed: "December 2026"
course: "MECH 4301, Composites"
team: "Team of 5"
highlight: "~80% natural materials"
myContribution:
  - Three concepts in SolidWorks, the MATLAB comparison and the decision matrix that picked the final one.
  - Final CAD of the ski (7 layer parts, drawing, material library, rendering).
  - FEA for three load cases, with a mesh convergence study.
  - Ply-by-ply Tsai-Wu check in SolidWorks and a second check in The Laminator.
  - Checking all FEA results against hand calculations in MATLAB.
  - Failure assessment, rider rating and the report conclusion.
teamContribution:
  - Literature review, loads and snow model, material selection and properties, and the bill of materials and cost.
cover: ./render.jpg
coverAlt: Rendering of the final ski with the PA11 topsheet, ash sidewall and base visible
writeupPending: false
downloads: []
featured: true
order: 7
---

## The goal

Can you build a ski without glass or carbon fibre? Our team designed an all-mountain ski for an 80 kg rider using flax fibre, bio-based epoxy and a poplar core. It came out about 80% natural material by weight.

I designed the three concepts, then did the final CAD and all of the analysis.

## Picking a concept

All three concepts have the same outside shape, so only the inside changes. I modelled each one layer by layer in SolidWorks and wrote a MATLAB script to compare stiffness, weight and cost.

![Cross-sections of the three concepts at the waist, with SolidWorks section views](./concepts.png)

| | Full natural | Flax–carbon hybrid | Basalt–flax cap |
|---|---|---|---|
| Bending stiffness EI | 304 N·m² | **346 N·m²** | 262 N·m² |
| Torsional stiffness GJ | 179 N·m² | 154 N·m² | **237 N·m²** |
| Mass per ski | 1.58 kg | **1.39 kg** | 1.58 kg |
| Natural content | **80%** | 75% | 57% |
| Decision matrix (out of 500) | **456** | 394 | 413 |

Full natural won, and it stayed on top even when I changed the weights.

## The design

1750 mm long, 130 / 89 / 115 mm at the tip, waist and tail, with a 15.2 m sidecut. Flax faces in a [0/+45/−45] layup around a poplar core, ash sidewalls, steel edges and a bio-PA11 topsheet. 1.58 kg per ski.

![Final drawing with Section A-A showing the layer stack at the boot](./drawing.png)

## Will it break?

I checked it three different ways:

1. **Solid FEA in SolidWorks** on an elastic "snow" base, for a carved turn, a hard landing (5.3× body weight) and a turn with edging torque. A mesh study showed the results had settled (under 1% change).
2. **Ply-by-ply Tsai-Wu shell model.** Von Mises doesn't work for wood and flax, since they're much weaker across the grain. This found the real weak spot: the top of the poplar core under the binding, factor of safety 2.85.
3. **Lamination theory in The Laminator** as a separate check. It gave 2.72 in the same spot.

![Tsai-Wu factor of safety, worst ply, in a hard landing](./tsai-wu-fos.jpg)

Then I checked everything against hand calculations in MATLAB:

| | Hand calc | Software | Difference |
|---|---|---|---|
| Carved-turn deflection | 0.370 mm | 0.371 mm | +0.4% |
| Hard-landing deflection | 1.409 mm | 1.413 mm | +0.3% |
| Steel edge stress | 76.3 MPa | 74.1 MPa | −2.9% |
| Core factor of safety | 2.71 | 2.72 / 2.85 | 0–5% |

All three methods agreed within about 5%.

## Result

The worst-case factor of safety is 2.7 to 2.85 in a hard landing, and about 1.6 on soft spring snow, still above our 1.5 target. Rated for riders up to 80 kg. The loads were static, so fatigue and impact are next, along with testing real laminate samples.

**Biggest takeaway:** Von Mises said the ski was fine. The right failure criterion showed where it would actually break.
