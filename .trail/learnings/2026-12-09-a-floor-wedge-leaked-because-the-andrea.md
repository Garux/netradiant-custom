---
title: "A floor wedge leaked because the leaf had no volume to compare slivers with; bound it by its own portals in the leak pass, and run the sanitizer lane"
author: Andrea-dintino
date: 2026-12-09
branch: main
cost: { minutes: 44, tokens: 378459 }
id: l-2dcf45ff
scope: repo
status: active
src: agent
touches:
  - tools/quake3/q3map2/brush.cpp
  - README.md
  - regression_tests/auto-pigeon/P02_P05_portal_controls/README.txt
  - regression_tests/auto-pigeon/P02_P05_portal_controls/maps/p06_corner_open_floor_wedge.map
  - regression_tests/auto-pigeon/cases.json
  - regression_tests/auto-pigeon/generate.py
  - regression_tests/auto-pigeon/known-failures.json
---

## Decided
The floor wedge left red by NEW_1014 was air inside the floor brush, held open by a leaf with no volume: cut out of the block grid by x=0, y=0 and one mitre plane, the leaf has three ancestor planes, which enclose nothing, so LeafVolume returned an empty brush and both brush.cpp passes (FillCoveredLeaves, CutLeaf_r) skipped it. In the leak pass such a leaf is now closed by the box its own portals span. The first pass keeps asking the ancestors only, so a map that seals keeps its tree and its plane table (118 cases compared with the base program: only the two floor-wedge rows differ in verdict or PRT; every lump of P01.sliver.bend_a, the one case that differed in bytes, is equal).

## Tried and ruled out
Adding the bounding planes in the first pass too: it sealed the same row but appended unused planes to the plane lump of sealed maps (69 on P01.sliver.bend_a), a visible BSP change with no behaviour behind it. Assuming a BSP byte difference means a changed compile: five cases differ between two runs of one binary (padding outside the lumps), so compare lump by lump, and compile each case several times before blaming the change.

## Watch out
The sanitizer lane found what every release build survived: BrushFromPlanes left brush_t's flags uninitialised and the new move-assignment read them (UBSan: load of value 214 for bool). brush_t is not value-initialised unless you ask; build such a brush with `brush_t b{}`. Release builds, acceptance and the source rebuild were all green on the first commit, so the ASan+UBSan lane is not optional for a compiler change here. The three leaks left at 30000 units run through the joint at wall height, not the floor: they are the portal mechanism, not this one.

In the code: tools/quake3/q3map2/brush.cpp BrushFromPlanes, LeafVolume(leaf, bounded), CutLeaf_r; cases P06.corner.floor_wedge, P06.corner.open_floor_wedge.
