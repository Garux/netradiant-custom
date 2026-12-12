---
title: "A mitre corner leaked by where the float grid fell, not by distance from the origin: the node portal must stay in double until its portals clip it"
author: Andrea-dintino
date: 2026-12-07
branch: main
cost: { minutes: 21, tokens: 380736 }
id: l-fbeaf655
scope: repo
status: active
src: agent
touches:
  - README.md
  - regression_tests/auto-pigeon/P02_P05_portal_controls/README.txt
  - regression_tests/auto-pigeon/P02_P05_portal_controls/maps/p06_corner_d.map
  - regression_tests/auto-pigeon/P02_P05_portal_controls/maps/p06_corner_e.map
  - regression_tests/auto-pigeon/P02_P05_portal_controls/maps/p06_corner_f.map
  - regression_tests/auto-pigeon/P02_P05_portal_controls/maps/p06_corner_floor_wedge.map
  - regression_tests/auto-pigeon/P02_P05_portal_controls/maps/p06_corner_g.map
  - regression_tests/auto-pigeon/P02_P05_portal_controls/maps/p06_corner_open_residual.map
  - regression_tests/auto-pigeon/cases.json
  - regression_tests/auto-pigeon/generate.py
---

## Decided
The P06 residual was the float conversion of an unbounded base winding. A node near the root has a base winding about 2^18 across after its parents' planes; only the node's own portals (the headnode's six) bound it. Float neighbours at that size are 0.016 to 0.03 apart, so converting before the bounding chop put the far vertices up to 0.004 off the plane, and every later cut inherited that at the corner (portal 0.002 to 0.004 wide, tolerance about 0.0012). Chop in double by the node's portals, convert once. Measured by sweeping one closed corner over a grid: 2994 of 16641 leaked before, 1 after; near the origin leaked as often (16 percent) as far away.

## Tried and ruled out
Reading the 160-corner result as "one in 160" and the residual as a one-off: a sweep of the same map moved over a grid showed the leak rate was about 18 percent everywhere, so P06.corner.a/b/c passed by luck of phase. Blaming SplitNodePortals' float clip or widening the degeneracy tolerance: the first off-plane winding is the base winding itself, before any split. A trace that prints each vertex's distance from its portal's own plane after every winding operation found it in minutes.

## Watch out
The last corner that still leaks (offset -16,-16) is a different mechanism: air inside the floor brush where the two mitre planes cut it, the P01 sliver case, not a portal. Probe the compiled BSP along the pointfile route before assuming the portal stage. Pointfile coordinates are absolute; a trace that prints coordinates relative to the corner misleads.

In the code: tools/quake3/q3map2/portals.cpp BaseWindingForNodeAccu, MakeNodePortal; cases P06.corner.d..g, floor_wedge.
