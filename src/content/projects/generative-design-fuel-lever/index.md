---
title: Fuel Nozzle Lever Optimization
summary: Modelled a fuel nozzle lever in SolidWorks, then used Fusion 360 generative design to find lighter versions in three aluminium alloys.
type: university
group: mech-design
status: Completed
categories: [CAD, FEA, Mechanical Design]
tools: [SolidWorks, Autodesk Fusion 360 (Generative Design)]
completed: "March 2025"
course: "MECH 3401, Mini Design Project 2"
team: Individual
myContribution:
  - Built the starting model, set up the generative study, ran it and compared the outcomes.
cover: ./setup.jpg
coverAlt: Fusion 360 generative design setup showing preserve geometry, loads and a generated lever shape
writeupPending: false
downloads: []
featured: true
order: 2
---

## The brief

Make a fuel nozzle lever lighter, strong enough, and actually manufacturable.

## What I did

I modelled the lever in SolidWorks, then set up a generative design study in Fusion 360: what the software had to keep (pivot, grip, valve slots), where it couldn't go, the squeeze load, and a safety factor target of 2.0. I ran it in three aluminium alloys: 7075, A356-T6 for casting, and AlSi10Mg for metal 3D printing.

![Loads and constraints on the preserve geometry](./constraints.jpg)

## Results

Two designs stood out: a cast A356-T6 version and a 3D-printed AlSi10Mg version. Both beat the safety target in simulation, and the printed one was slightly lighter with less stress. I recommended it, with the cast one as the better pick for mass production. Neither was built or tested.

![Outcome 3, AlSi10Mg](./outcome-3.jpg)

<!-- TO ADD (this note is not shown on the website):
Re-check the units, loads and reported mass (4.3–4.4 kg) and safety factors (336 / 625) in the original Fusion study before publishing exact numbers. They look unusually high for a fuel nozzle lever.
-->

**Takeaway:** how you plan to make a part changes the shape you get. Material and process are design decisions.
