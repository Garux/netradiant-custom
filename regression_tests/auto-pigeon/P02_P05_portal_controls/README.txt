P02_P05_portal_controls — Auto-Pigeon regression cases (written by ../generate.py; run by ci/auto-pigeon/regress.py)

P02.mitre.overlap: control: two boards of a wall overlap at a near-parallel seam: closed
  map: maps/p02_overlap.map
  mechanism: none (control)
  the source is sealed
  stages: bsp + vis + light

  The seam faces are near-parallel and the boards overlap 0.12 to 0.17 along it. Nothing is open.

  - open [-192, -192, 128]: room air beside the player start
  - solid [-264, -192, 128]: inside the -x wall
  - solid [-192, -192, -8]: inside the floor
  - drawn [-200, -200, 0]: floor, seen from the room
  - drawn [-200, -200, 256]: ceiling, seen from the room
  - drawn [-256, -200, 64]: -x wall, seen from the room
  - drawn [-200, 256, 64]: +y wall, seen from the room
  - solid [264, -100, 128]: inside the +x wall
  - solid [264, 90, 128]: inside the +x wall
  - solid [264, 110, 128]: inside the +x wall

P02.mitre.shared: control: two boards share one tilted face: closed
  map: maps/p02_shared.map
  mechanism: none (control)
  the source is sealed
  stages: bsp

  One seam plane, 0.09 degrees off the axis, shared by both boards.

  - open [-192, -192, 128]: room air beside the player start
  - solid [-264, -192, 128]: inside the -x wall
  - solid [-192, -192, -8]: inside the floor
  - drawn [-200, -200, 0]: floor, seen from the room
  - drawn [-200, -200, 256]: ceiling, seen from the room
  - drawn [-256, -200, 64]: -x wall, seen from the room
  - drawn [-200, 256, 64]: +y wall, seen from the room
  - solid [264, -100, 128]: inside the +x wall
  - solid [264, 90, 128]: inside the +x wall
  - solid [264, 110, 128]: inside the +x wall

P02.mitre.open_014: a real near-parallel seam, closed at the floor and 0.14 wide at the ceiling, leaks
  map: maps/p02_open_014.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The opening traced on a real map: seam faces a fraction of a degree apart, opening with height. A
  slot this shape is real, so the map leaks through the seam's wide end. Upstream drops the portals
  and reads it sealed; that disagreement is the fork being right. The route must cross the seam.


P02.mitre.open_02: a real near-parallel seam, closed at the floor and 0.2 wide at the ceiling, leaks
  map: maps/p02_open_02.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The opening traced on a real map: seam faces a fraction of a degree apart, opening with height. A
  slot this shape is real, so the map leaks through the seam's wide end. Upstream drops the portals
  and reads it sealed; that disagreement is the fork being right. The route must cross the seam.


P03.needle.closed_00005: a sealed room with a needle portal 0.0005 wide stays sealed
  map: maps/p03_closed_00005.map
  mechanism: none (control)
  the source is sealed
  stages: bsp

  A portal 240 long is cut to a needle around the degeneracy tolerance (portals.cpp, about 0.001 plus
  float rounding). A rejected piece folds the whole portal into the other child: if a live piece past
  the fold could join leaves that do not touch, as EricW's folded portal did at 0.12, this sealed room
  would leak.

  - open [-192, -192, 128]: room air beside the player start
  - solid [-264, -192, 128]: inside the -x wall
  - solid [-192, -192, -8]: inside the floor
  - drawn [-200, -200, 0]: floor, seen from the room
  - drawn [-200, -200, 256]: ceiling, seen from the room
  - drawn [-256, -200, 64]: -x wall, seen from the room
  - drawn [-200, 256, 64]: +y wall, seen from the room
  - solid [264, -100, 128]: inside the +x wall
  - solid [264, 90, 128]: inside the +x wall
  - solid [264, 110, 128]: inside the +x wall

P03.needle.closed_0001: a sealed room with a needle portal 0.001 wide stays sealed
  map: maps/p03_closed_0001.map
  mechanism: none (control)
  the source is sealed
  stages: bsp

  A portal 240 long is cut to a needle around the degeneracy tolerance (portals.cpp, about 0.001 plus
  float rounding). A rejected piece folds the whole portal into the other child: if a live piece past
  the fold could join leaves that do not touch, as EricW's folded portal did at 0.12, this sealed room
  would leak.

  - open [-192, -192, 128]: room air beside the player start
  - solid [-264, -192, 128]: inside the -x wall
  - solid [-192, -192, -8]: inside the floor
  - drawn [-200, -200, 0]: floor, seen from the room
  - drawn [-200, -200, 256]: ceiling, seen from the room
  - drawn [-256, -200, 64]: -x wall, seen from the room
  - drawn [-200, 256, 64]: +y wall, seen from the room
  - solid [264, -100, 128]: inside the +x wall
  - solid [264, 90, 128]: inside the +x wall
  - solid [264, 110, 128]: inside the +x wall

P03.needle.closed_00015: a sealed room with a needle portal 0.0015 wide stays sealed
  map: maps/p03_closed_00015.map
  mechanism: none (control)
  the source is sealed
  stages: bsp

  A portal 240 long is cut to a needle around the degeneracy tolerance (portals.cpp, about 0.001 plus
  float rounding). A rejected piece folds the whole portal into the other child: if a live piece past
  the fold could join leaves that do not touch, as EricW's folded portal did at 0.12, this sealed room
  would leak.

  - open [-192, -192, 128]: room air beside the player start
  - solid [-264, -192, 128]: inside the -x wall
  - solid [-192, -192, -8]: inside the floor
  - drawn [-200, -200, 0]: floor, seen from the room
  - drawn [-200, -200, 256]: ceiling, seen from the room
  - drawn [-256, -200, 64]: -x wall, seen from the room
  - drawn [-200, 256, 64]: +y wall, seen from the room
  - solid [264, -100, 128]: inside the +x wall
  - solid [264, 90, 128]: inside the +x wall
  - solid [264, 110, 128]: inside the +x wall

P03.needle.closed_0002: a sealed room with a needle portal 0.002 wide stays sealed
  map: maps/p03_closed_0002.map
  mechanism: none (control)
  the source is sealed
  stages: bsp

  A portal 240 long is cut to a needle around the degeneracy tolerance (portals.cpp, about 0.001 plus
  float rounding). A rejected piece folds the whole portal into the other child: if a live piece past
  the fold could join leaves that do not touch, as EricW's folded portal did at 0.12, this sealed room
  would leak.

  - open [-192, -192, 128]: room air beside the player start
  - solid [-264, -192, 128]: inside the -x wall
  - solid [-192, -192, -8]: inside the floor
  - drawn [-200, -200, 0]: floor, seen from the room
  - drawn [-200, -200, 256]: ceiling, seen from the room
  - drawn [-256, -200, 64]: -x wall, seen from the room
  - drawn [-200, 256, 64]: +y wall, seen from the room
  - solid [264, -100, 128]: inside the +x wall
  - solid [264, 90, 128]: inside the +x wall
  - solid [264, 110, 128]: inside the +x wall

P03.needle.closed_0003: a sealed room with a needle portal 0.003 wide stays sealed
  map: maps/p03_closed_0003.map
  mechanism: none (control)
  the source is sealed
  stages: bsp

  A portal 240 long is cut to a needle around the degeneracy tolerance (portals.cpp, about 0.001 plus
  float rounding). A rejected piece folds the whole portal into the other child: if a live piece past
  the fold could join leaves that do not touch, as EricW's folded portal did at 0.12, this sealed room
  would leak.

  - open [-192, -192, 128]: room air beside the player start
  - solid [-264, -192, 128]: inside the -x wall
  - solid [-192, -192, -8]: inside the floor
  - drawn [-200, -200, 0]: floor, seen from the room
  - drawn [-200, -200, 256]: ceiling, seen from the room
  - drawn [-256, -200, 64]: -x wall, seen from the room
  - drawn [-200, 256, 64]: +y wall, seen from the room
  - solid [264, -100, 128]: inside the +x wall
  - solid [264, 90, 128]: inside the +x wall
  - solid [264, 110, 128]: inside the +x wall

P03.needle.closed_005: a sealed room with a needle portal 0.05 wide stays sealed
  map: maps/p03_closed_005.map
  mechanism: none (control)
  the source is sealed
  stages: bsp

  A portal 240 long is cut to a needle around the degeneracy tolerance (portals.cpp, about 0.001 plus
  float rounding). A rejected piece folds the whole portal into the other child: if a live piece past
  the fold could join leaves that do not touch, as EricW's folded portal did at 0.12, this sealed room
  would leak.

  - open [-192, -192, 128]: room air beside the player start
  - solid [-264, -192, 128]: inside the -x wall
  - solid [-192, -192, -8]: inside the floor
  - drawn [-200, -200, 0]: floor, seen from the room
  - drawn [-200, -200, 256]: ceiling, seen from the room
  - drawn [-256, -200, 64]: -x wall, seen from the room
  - drawn [-200, 256, 64]: +y wall, seen from the room
  - solid [264, -100, 128]: inside the +x wall
  - solid [264, 90, 128]: inside the +x wall
  - solid [264, 110, 128]: inside the +x wall

P03.needle.open_0001: the same needle 0.001 wide in a room with a real slot: the slot leaks
  map: maps/p03_open_0001.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The negative control of the sealed needles: the leak goes through the real slot.


P03.needle.open_0002: the same needle 0.002 wide in a room with a real slot: the slot leaks
  map: maps/p03_open_0002.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The negative control of the sealed needles: the leak goes through the real slot.


P04.degenerate.repeated: a floor side with two equal points: the outcome is a leak, never a sealed pass
  map: maps/p04_repeated.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The side makes no plane, so the brush cannot enclose anything and the room is open. The compiler
  must finish and report that leak: an input it cannot use must not read sealed. Upstream's base
  crashes on the repeated, collinear and huge forms.


P04.degenerate.collinear: a floor side with three collinear points: the outcome is a leak, never a sealed pass
  map: maps/p04_collinear.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The side makes no plane, so the brush cannot enclose anything and the room is open. The compiler
  must finish and report that leak: an input it cannot use must not read sealed. Upstream's base
  crashes on the repeated, collinear and huge forms.


P04.degenerate.nan: a floor side with a coordinate that is not a number: the outcome is a leak, never a sealed pass
  map: maps/p04_nan.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The side makes no plane, so the brush cannot enclose anything and the room is open. The compiler
  must finish and report that leak: an input it cannot use must not read sealed. Upstream's base
  crashes on the repeated, collinear and huge forms.


P04.degenerate.inf: a floor side with an infinite coordinate: the outcome is a leak, never a sealed pass
  map: maps/p04_inf.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The side makes no plane, so the brush cannot enclose anything and the room is open. The compiler
  must finish and report that leak: an input it cannot use must not read sealed. Upstream's base
  crashes on the repeated, collinear and huge forms.


P04.degenerate.huge: a floor side with a coordinate far past any world: the outcome is a leak, never a sealed pass
  map: maps/p04_huge.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The side makes no plane, so the brush cannot enclose anything and the room is open. The compiler
  must finish and report that leak: an input it cannot use must not read sealed. Upstream's base
  crashes on the repeated, collinear and huge forms.


P04.degenerate.garbage: a floor side with text where a number belongs: the outcome is a leak, never a sealed pass
  map: maps/p04_garbage.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The side makes no plane, so the brush cannot enclose anything and the room is open. The compiler
  must finish and report that leak: an input it cannot use must not read sealed. Upstream's base
  crashes on the repeated, collinear and huge forms.


P05.wedge.through_wall: two near-parallel hint planes cross a wall: closed, read as leaking
  map: maps/p05_through_wall.map
  mechanism: sliver
  the source is sealed
  stages: bsp

  The planes are 0.05 to 0.08 apart inside the wall. The sliver mechanism of P01 on the smallest map
  that shows it, except that here no plane of the wall bounds the wedge: the wall's faces, reaching
  less than 0.1 past the second plane, do not enter it either, so one leaf runs from the room through
  the wall to the void.

  - open [-192, -192, 128]: room air beside the player start
  - solid [-264, -192, 128]: inside the -x wall
  - solid [-192, -192, -8]: inside the floor
  - drawn [-200, -200, 0]: floor, seen from the room
  - drawn [-200, -200, 256]: ceiling, seen from the room
  - drawn [-256, -200, 64]: -x wall, seen from the room
  - drawn [-200, 256, 64]: +y wall, seen from the room
  - solid [264, -100, 128]: inside the +x wall
  - solid [264, 90, 128]: inside the +x wall
  - solid [264, 110, 128]: inside the +x wall
  - solid [264, 100, 128]: the wall, between the two planes

P05.wedge.slot_through: the same wedge with a real slot through the wedge: the slot leaks
  map: maps/p05_slot_through.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The negative control of the repair for P01 and P05, where it works. A brush is only ever taken for
  solid where it is: the slot is not brush, so it stays open.


P05.wedge.slot_beside: the same wedge with a real slot beside the wedge: the slot leaks
  map: maps/p05_slot_beside.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The negative control of the repair for P01 and P05, where it works. A brush is only ever taken for
  solid where it is: the slot is not brush, so it stays open.


P05.wedge.slot_band: the same wedge with a real slot 0.08 wide, through the wedge: the slot leaks
  map: maps/p05_slot_band.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The negative control of the repair for P01 and P05, where it works. A brush is only ever taken for
  solid where it is: the slot is not brush, so it stays open.


P06.corner.a: a mitred corner closed in the source reads sealed
  map: maps/p06_corner_a.map
  mechanism: rounding
  the source is sealed
  stages: bsp

  The faces of the two walls are 0.18 degrees apart and meet exactly at the outer corner: an opening
  0.14 wide at the inner corner that closes to nothing. Hint planes extend the joint past the corner,
  as neighbouring brushes do on a real map. Rounding alone left a portal 0.003 wide along that line,
  wider than the degeneracy tolerance: the portal of a node near the root is a polygon 2^18 across
  until its portals clip it, and converting it to float first moved its far vertices up to 0.004 off
  their plane. Which corners read as a leak followed where the float grid fell, not how far from the
  origin the corner was (about 18 in 100 of the corners in a 1024 unit square).

  - open [-4664, 1832, 96]: room air
  - solid [-4848, 1732, 96]: inside the west wall

P06.corner.b: a mitred corner closed in the source reads sealed
  map: maps/p06_corner_b.map
  mechanism: rounding
  the source is sealed
  stages: bsp

  The faces of the two walls are 0.18 degrees apart and meet exactly at the outer corner: an opening
  0.14 wide at the inner corner that closes to nothing. Hint planes extend the joint past the corner,
  as neighbouring brushes do on a real map. Rounding alone left a portal 0.003 wide along that line,
  wider than the degeneracy tolerance: the portal of a node near the root is a polygon 2^18 across
  until its portals clip it, and converting it to float first moved its far vertices up to 0.004 off
  their plane. Which corners read as a leak followed where the float grid fell, not how far from the
  origin the corner was (about 18 in 100 of the corners in a 1024 unit square).

  - open [4936, -3544, 96]: room air
  - solid [4752, -3644, 96]: inside the west wall

P06.corner.c: a mitred corner closed in the source reads sealed
  map: maps/p06_corner_c.map
  mechanism: rounding
  the source is sealed
  stages: bsp

  The faces of the two walls are 0.18 degrees apart and meet exactly at the outer corner: an opening
  0.14 wide at the inner corner that closes to nothing. Hint planes extend the joint past the corner,
  as neighbouring brushes do on a real map. Rounding alone left a portal 0.003 wide along that line,
  wider than the degeneracy tolerance: the portal of a node near the root is a polygon 2^18 across
  until its portals clip it, and converting it to float first moved its far vertices up to 0.004 off
  their plane. Which corners read as a leak followed where the float grid fell, not how far from the
  origin the corner was (about 18 in 100 of the corners in a 1024 unit square).

  - open [-4088, -2776, 96]: room air
  - solid [-4272, -2876, 96]: inside the west wall

P06.corner.residual: a mitred corner closed in the source reads sealed
  map: maps/p06_corner_residual.map
  mechanism: rounding
  the source is sealed
  stages: bsp

  The faces of the two walls are 0.18 degrees apart and meet exactly at the outer corner: an opening
  0.14 wide at the inner corner that closes to nothing. Hint planes extend the joint past the corner,
  as neighbouring brushes do on a real map. Rounding alone left a portal 0.003 wide along that line,
  wider than the degeneracy tolerance: the portal of a node near the root is a polygon 2^18 across
  until its portals clip it, and converting it to float first moved its far vertices up to 0.004 off
  their plane. Which corners read as a leak followed where the float grid fell, not how far from the
  origin the corner was (about 18 in 100 of the corners in a 1024 unit square).

  - open [2056, 776, 96]: room air
  - solid [1872, 676, 96]: inside the west wall

P06.corner.d: a mitred corner closed in the source reads sealed
  map: maps/p06_corner_d.map
  mechanism: rounding
  the source is sealed
  stages: bsp

  The faces of the two walls are 0.18 degrees apart and meet exactly at the outer corner: an opening
  0.14 wide at the inner corner that closes to nothing. Hint planes extend the joint past the corner,
  as neighbouring brushes do on a real map. Rounding alone left a portal 0.003 wide along that line,
  wider than the degeneracy tolerance: the portal of a node near the root is a polygon 2^18 across
  until its portals clip it, and converting it to float first moved its far vertices up to 0.004 off
  their plane. Which corners read as a leak followed where the float grid fell, not how far from the
  origin the corner was (about 18 in 100 of the corners in a 1024 unit square).

  - open [360, 360, 96]: room air
  - solid [176, 260, 96]: inside the west wall

P06.corner.e: a mitred corner closed in the source reads sealed
  map: maps/p06_corner_e.map
  mechanism: rounding
  the source is sealed
  stages: bsp

  The faces of the two walls are 0.18 degrees apart and meet exactly at the outer corner: an opening
  0.14 wide at the inner corner that closes to nothing. Hint planes extend the joint past the corner,
  as neighbouring brushes do on a real map. Rounding alone left a portal 0.003 wide along that line,
  wider than the degeneracy tolerance: the portal of a node near the root is a polygon 2^18 across
  until its portals clip it, and converting it to float first moved its far vertices up to 0.004 off
  their plane. Which corners read as a leak followed where the float grid fell, not how far from the
  origin the corner was (about 18 in 100 of the corners in a 1024 unit square).

  - open [-56, 328, 96]: room air
  - solid [-240, 228, 96]: inside the west wall

P06.corner.f: a mitred corner closed in the source reads sealed
  map: maps/p06_corner_f.map
  mechanism: rounding
  the source is sealed
  stages: bsp

  The faces of the two walls are 0.18 degrees apart and meet exactly at the outer corner: an opening
  0.14 wide at the inner corner that closes to nothing. Hint planes extend the joint past the corner,
  as neighbouring brushes do on a real map. Rounding alone left a portal 0.003 wide along that line,
  wider than the degeneracy tolerance: the portal of a node near the root is a polygon 2^18 across
  until its portals clip it, and converting it to float first moved its far vertices up to 0.004 off
  their plane. Which corners read as a leak followed where the float grid fell, not how far from the
  origin the corner was (about 18 in 100 of the corners in a 1024 unit square).

  - open [-3640, 712, 96]: room air
  - solid [-3824, 612, 96]: inside the west wall

P06.corner.g: a mitred corner closed in the source reads sealed
  map: maps/p06_corner_g.map
  mechanism: rounding
  the source is sealed
  stages: bsp

  The faces of the two walls are 0.18 degrees apart and meet exactly at the outer corner: an opening
  0.14 wide at the inner corner that closes to nothing. Hint planes extend the joint past the corner,
  as neighbouring brushes do on a real map. Rounding alone left a portal 0.003 wide along that line,
  wider than the degeneracy tolerance: the portal of a node near the root is a polygon 2^18 across
  until its portals clip it, and converting it to float first moved its far vertices up to 0.004 off
  their plane. Which corners read as a leak followed where the float grid fell, not how far from the
  origin the corner was (about 18 in 100 of the corners in a 1024 unit square).

  - open [-4152, 4808, 96]: room air
  - solid [-4336, 4708, 96]: inside the west wall

P06.corner.floor_wedge: a mitred corner closed in the source: the wedge between the mitre planes is air inside the floor
  map: maps/p06_corner_floor_wedge.map
  mechanism: sliver
  the source is sealed
  stages: bsp

  The portal repair of P06.corner.residual does not reach this corner: its leak goes up through the
  floor. The two mitre planes (0.18 degrees apart) cut the floor brush, the wedge between them is
  thinner than 0.1 and holds no brush fragment, and the leaf stays air from under the map up to the
  wedge above the floor: the sliver mechanism of P01 on a floor. The leaf is cut out of the block grid
  by one mitre plane, so its three ancestor planes enclose nothing and it had no volume to compare the
  slivers with: it was neither filled nor cut. It is now bounded by the box its own portals span, cut
  along the floor's planes when the map would leak, and the part inside the floor is filled.

  - open [184, 184, 96]: room air
  - solid [0, 84, 96]: inside the west wall
  - solid [-0.033500000000000085, 0.03369999999999962, 24]: inside the floor, between the two mitre planes

P06.corner.open: the same corner, its walls 0.25 apart at the outer corner: a real opening leaks
  map: maps/p06_corner_open.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The negative control of P06: move the south wall's mitre so the joint does not close, and the same
  map leaks.


P06.corner.open_residual: the same corner, its walls 0.25 apart at the outer corner: a real opening leaks
  map: maps/p06_corner_open_residual.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The negative control of P06: move the south wall's mitre so the joint does not close, and the same
  map leaks. At the corner the repair of P06.corner.residual is for, so that repair is shown not to
  close a real opening.


P06.corner.open_floor_wedge: the same corner, its walls 0.25 apart at the outer corner: a real opening leaks
  map: maps/p06_corner_open_floor_wedge.map
  mechanism: none (control)
  the source leaks
  stages: bsp

  The negative control of P06: move the south wall's mitre so the joint does not close, and the same
  map leaks. At the corner of P06.corner.floor_wedge, where the leaf under the floor is bounded and
  filled, so that repair is shown not to close a real opening.
