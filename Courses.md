# Courses

How a course is built and measured, and the courses that ship. See also [Course tool](Course-Tool) (how courses are laid out and written), [Course conditions](Course-Conditions) (racing a course in other conditions), [Wave changes](Wave-Changes), [Weather](Weather) and [Races](Races).

## How a course works

A course is a scene whose root is a `Course` node (`course/course.gd`), with the water, sun, terrain and scenery as children, and a `CourseInfo` (`levels/<id>.course.tres`: id, name, conditions line, menu order, scene, menu map, optional `overrides` and `weathers`). `Race` (`race/race.tscn`) instantiates the course scene named in the `CourseInfo`, spawns the racers on the starting grid and runs the race, so one race scene serves every course. Courses are laid out with the [Course tool](Course-Tool), never by editing the scene.

- **Conditions.** The scene sets the waves (`OceanSurface.wave_set`), the sky (`WorldEnvironment.environment`), the water's look (`OceanSurface.shader_overrides`), the tide (`Course.lap_levels`), the waves per lap (`Course.lap_waves`) and the sun (its `DirectionalLight3D`). A `CourseInfo`'s `overrides` can change any of them; see [Course conditions](Course-Conditions).
- **Centre line.** `Course.control_points` (world x, z) and `half_widths` (one per point) define a closed centripetal Catmull-Rom curve, sampled every 1 m and turned so that sample 0 lies on the `StartLine` marker. Offsets along it (0 at the start line, up to `Course.length`) are how the game measures progress, places things and draws the racing line. Keep the course node at the origin, unrotated: everything is in world space.
- **Walls.** Invisible `StaticBody3D` boxes (physics layer 3, no friction, slight bounce) stand `half_width` either side of the centre line. On the inside of a turn tighter than the half width, the offset line would cross itself; those loops are cut out where the line crosses (`Course._remove_loops`), so the wall follows the inside of the turn. The walls reach from 6 m under the water to 18 m above it, above any jump. Floats mark them on the water (`wall_float.gdshader`). Every wall point is at least 2.5 m deep, so the walls, not the seabed, stop a craft.
- **Progress.** `Course.track()` finds the nearest centre-line sample, searching only ±24 samples around the last one, so a racer can't jump to another part of the course that lies close by (the legs either side of Gull Cove's hairpin spit are 45 m apart). It refines between samples and keeps `distance`, which grows by one course length per lap; race positions sort by it. `Course.relocate()` searches the whole line after a teleport and keeps `distance` continuous.
- **Gates.** Each `Buoy` under the course's `Buoys` node (in order of travel) becomes a `CourseGate`: a line through the buoy, square to the centre line there, reaching to both walls plus 6 m. A racer passes it when its movement between two physics ticks crosses the line going forward; the crossing point says which side it passed on. Red buoys are kept on the racer's right (pass to their left), yellow buoys on the left. The race checks the next three gates, so crossing a later gate first counts the skipped ones as missed; a gate left 30 m behind without a crossing (after a teleport) is missed too. The finish line is a gate at offset 0; a lap counts when the racer crosses it forward having travelled at least one course length minus 60 m since the last lap, so crossing it at the start, backwards, or back and forth never counts.
- **Buoys** are moored `RigidBody3D`s (80 kg, physics layer 4): springs pull each to its anchor, to the water height and upright along the waves. A head-on hit at 50 km/h costs the craft 30% of its speed and pushes the buoy 2 m, after which it swings back; as a kinematic body it had stopped the craft dead. Gates use the anchor position. Buoys flash white when the player passes them and dark on a miss, and can carry a lamp (`Buoy.lamp_energy`).
- **Ramps** (`course/ramp.gd`) are code-built wedges (physics layer 1, friction 0.05) from 2 m under the water's rest level to a 1.8 m lip over 12 m (17.6°), so a craft always meets the slope even in Gull Cove Swell's 1.81 m troughs. The jet has no water on the ramp, so the craft coasts up it. `ramp_bottom` in the spec makes a deeper ramp at the same slope. `Course.wave_height_limit()` is the shallowest ramp foot under the lowest tide less 0.2 m: deeper troughs bare a ramp's front edge, and riders hit it head-on.
- **Physics layers** (`physics_layers.gd`): 1 scenery (terrain, rocks, ramps, gate pylons; the chase camera's ray stops at these), 2 craft, 3 course walls, 4 floating things (buoys, crates). Jet skis collide with all four.
- **Swappable models.** Buoys, stunt rings, lamp posts and harbour buildings are built in code and each draws a child named "Model" in place of its own mesh. Ramps, rocks, piers and the start gate don't take one yet (issue #77).

## The courses

| Course | Conditions | Lap | How |
|---|---|---|---|
| Gull Cove | calm | 636 m | `cove_calm.tres` (troughs to −0.91 m). The first course, for learning the buoys. |
| Whitecap Point | choppy open sea | 908 m | `whitecap_chop.tres`. The craft hops off the chop on every straight. Long start straight with a ramp, a sweeping top, a chicane past a rock, a long bottom sweep. |
| Lantern Harbor | night, harbour lights | 1021 m | `night_environment.tres` (dark sky with stars, a moon disc, colour ambient light, glow), a dim blue moon low in the sky so its glitter shows the swells, `harbor_swell.tres` (troughs to −1.00 m). Piers with lamps and lit buildings along the north shore, a breakwater with red and green entrance lights, lit buoys and darker water. The course leaves through the breakwater gap and comes back round its east end. |
| Ebb Reef | the tide goes out each lap | 776 m | `Course.lap_levels` 0, −0.9, −1.8 m: when the leader starts lap 2 and 3 the rest level falls at 0.15 m/s and the announcer calls THE TIDE IS GOING OUT. Reef flats break the surface, four rocks hidden 0.6 m under the water on lap 1 stand up to 1.2 m above it on lap 3 (the computer riders' line avoids them from the start), and the ramps' lips rise from 1.8 m to 3.6 m above the water. The ramps start 4.2 m under the high-tide level (19 m long, same slope). Walls stay 4.3 m deep at high tide (2.5 m at low tide). |
| Gull Cove Swell | Gull Cove in a bigger swell | 636 m | Gull Cove's scene on `cove_swell.tres` (troughs to −1.81 m) through `CourseInfo.overrides`; see [Course conditions](Course-Conditions). |
| Gull Cove Reverse, Gull Cove Mirror | Gull Cove the other way round | 636 m | Written by the course tool's `--reverse` and `--mirror`; see [Course tool](Course-Tool). Not in a cup. |

Computer races (four riders, 3 laps): Gull Cove 40–45 s laps; Whitecap Point 58–60 s laps; Lantern Harbor about 60 s laps, Koa about 10 s ahead of the rest (issue #73); Ebb Reef (an elongated B: a long straight, a hairpin at the north end, an S through the reef) about 50 s laps, the field within 6 s. Every course with four computer riders on seeds 1–3 runs with no crashes and at most 3 misses by one rider; see [Testing](Testing).

### Gull Cove

A 636 m clockwise loop around a central island, laid out on a top-down map before building it: start straight north, a sweeping right, a three-buoy slalom east, a 155° right hairpin around a rock spit, two rock pillars on a narrow leg, a left kink, the ramp leg south, a right, the second ramp on the bottom leg, a right onto the start straight. Nine buoys a lap (5 red, 4 yellow); the slalom buoys sit 4 m either side of the centre line, so the racing line has to weave. Corridor half widths 16–22 m. The hairpin's centre line has a 10.8 m radius, about the craft's full-lock radius at top speed, so it needs a lift or a carve. Islands, sandbars and rocks fill the inside of the loop; every wall point is at least 2.5 m deep even with the islands' random coastline variation at its largest (`coast_noise`).

Over ramp 1 at 54 km/h the craft leaves the lip at 17.5° nose up, rises 2.8 m above the water, flies 1.4 s and lands at 45 km/h. Steering into the start straight's wall at 52 km/h, the craft stops 0.6 m inside the wall line (half the hull's width) and slides along it at 35 km/h.

## Tests

`course_buoys`, `course_laps`, `course_ramps`, `course_walls`, `course_reset`, one per course (`course_whitecap_point`: airborne over 5% of the time; `course_lantern_harbor`: night environment, over 20 lights, darker water; `course_ebb_reef`: the level at 0, −0.9 and −1.8 m on laps 1–3), `course_swell`, and `every_course` (see [Testing](Testing)).

## Rough edges

- The terrain is flat-shaded with 4 m cells, so the edges of shallow areas show straight facets through the water (issue #76).
