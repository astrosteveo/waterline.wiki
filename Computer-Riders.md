# Computer riders

How the computer rides: the racing line, steering, speed, traffic, stunts and mistakes. See also [Races](Races) and [Riders and craft](Riders-and-Craft).

`Race` spawns the player and one computer rider per entry in `opponents`, each on its own grid slot and its own default craft, with the same physics as the player. A computer rider's craft gets an `AIDriver` (`race/ai_driver.gd`) instead of a `PlayerInput`; it writes the same `RiderControls` every physics tick.

## The racing line

`RacingLine` (`race/racing_line.gd`) is built once per race from the course: a sideways offset from the centre line at every sample.

- Each buoy gives a key point 4 m past it on its marked side; real turns without a buoy (radius under 30 m, 35° or more) give a key point on the inside. The line holds each key from 12 m before to 6 m after and eases between them.
- **Ramps.** Each ramp gives two key points, at its leading edge and its lip, both where the line would cross the ramp's middle anyway, moved only as far as it takes to keep 1.2 m inside the ramp's sides (`ramp_margin`). Holding them, the line runs straight from 12 m before the ramp up it and off the lip. From 15 m before the leading edge to the lip (`ramp_approach`) the free gap a rider's moves are kept in is the ramp's width less that margin, so neither its wander nor a move round another craft takes it off the ramp. Held to the ramp's middle instead, the line swerved 1.5 m at the foot of Gull Cove's second ramp, which has a buoy 10 m before it, and riders in Gull Cove Swell's high waves launched turning and nose-dived (two crashes in the storm on seed 2).
- It is then fitted round the rocks (`Course.obstacles()`: every `Rock`, radius grown by its lumps, plus 2.2 m): ten rounds of averaging each sample with its neighbours 6 m either side, then pushing it back out of the rocks' way, so the line bends round each rock over several meters instead of jumping sideways at its edge.
- **High waves widen the berth** by `high_wave_margin` (5 m) for each meter the waves' height (`WaveSet.max_height()` as the race starts) passes 1 m. The crests throw a craft into the air, where it can't turn, and in a bend it flies wide. On Gull Cove Swell (1.81 m) Dax flew 5 m wide in a second off a crest in the bend before Rock1 and hit it on 4 seeds in 10; with the margin, 6.3 m there, none did (issue #66).
- It keeps a free gap per sample (walls, rocks, and at least 2.6 m on each buoy's passing side) that bounds every sideways shift a rider makes. Its curvature gives the speed it can be taken at. On Gull Cove it passes every buoy 2.6–3.9 m on its marked side and runs over both ramps.

Before issue #74 the line had no key points for ramps: riders took them only because they sat on the line, and a line moved round a rock or another craft could miss one. With them, over seeds 1–3, riders take 497 of the 504 ramps they reach in calm water (491 before). In the storm they still pass beside about one ramp in thirty, as before: on lap 1 at Ebb Reef's first ramp, 55 m after the start, where the pack is still spread from the grid; and coming round a buoy just before Ebb Reef's second ramp and Gull Cove Swell's second, where the waves swing them wide.

## Riding

- **Steering:** pure pursuit toward the line 6 m + 0.45 s ahead, never past the next buoy (so the rider passes it before turning for the next). Any sideways shift from the line is kept inside the narrowest free gap all the way from the craft to that point, not only at the point, so a move round another craft can't cut across a rock. The needed yaw rate is turned into a steer value with the craft's own turn rate; the rider carves (leans forward) when full lock isn't enough.
- **Speed:** looking 2 s ahead, the rider lifts off the throttle (and leans forward to drag more) if the line's curvature needs a lower speed than it could brake to, at 3.5 m/s², counting on the craft's turn rate and on 15 m/s² of sideways grip. Without the grip limit the riders entered the hairpin too fast, ran wide and hit the pillar after it.
- **In the air** the rider levels the nose to 4° up for a flat landing.
- **Stunts:** the rider judges each jump 0.1 s after take-off from the climb rate and height (air left = (v + √(v² + 2gh)) / g) and, half the time, barrel-rolls if the air left beats the roll by a margin that shrinks with skill and has some random misjudgement below skill 1, so a weaker rider can land mid-roll. Not with another craft within 10 m (`AIDriver.stunt_room`): a rolling craft can't steer, and riders rolling off a ramp side by side landed in each other.
- **Traffic:** a craft within 14 m ahead and 2.5 m to the side moves the rider's target 3.5 m to the other side to pass it, shrinking to nothing in turns tighter than about 25 m. A craft alongside (within 3 m back to 4 m ahead) moves it 2.4 m away. Alongside a craft that is further round the course, with a buoy within 30 m or a tight turn, the rider eases to 60% throttle and drops in behind it; closing more than 2 m/s faster on a craft right in front, to 30%. Without these, four riders reached the slalom side by side and missed five buoys in three seconds, and the pack pushed riders wide into the rock after the hairpin.
- **Ramps:** from 30 m before a ramp to 35 m past it (`RacingLine.near_ramp`, from the ramps' offsets) the rider makes no overtaking move, so it launches on its line, and eases to 60% throttle with a craft less than 18 m ahead in its lane (`AIDriver.ramp_gap`). Without these, riders launched nose to tail and the follower landed on the leader as it landed and slowed, or launched off line into the rock past the ramp (issue #88: three such crashes on Gull Cove's ramps over seeds 1–3 once the craft were rebalanced). With them the every-course race also misses fewer buoys (30 calm, 42 in the storm, from 44 and 45).
- **Stuck:** under 1.5 m/s or going the wrong way for 1.8 s, with the rider aboard, it resets itself (`Race.rescue`).
- **Catch-up:** up to 5% more thrust when 120 m or more behind the player and 5% less when that far ahead (`RaceRules.catch_up`).

## Skill and mistakes

**Skill** (0 to 1; Koa 0.9, Ines 0.8, Dax 0.7, and a cup can add to it) sets the throttle cap (80% at 0, full at 1), the grip it counts on (80–100%), how late it reacts (0.16 s at 0, 0.04 s at 1), a slow wander off the line (up to 3 m at 0), and how boldly it takes the turns each lap (cautious on the whole at low skill, but sometimes overcooking a lap and running wide). At skill 1.0 the driver makes no random choices, so the seed changes nothing.

**Mistakes:** once per lap, with a chance of 80% × (1 − skill), the rider picks one buoy to take on the wrong side (aiming for the wrong side of that buoy ignores the 2.6 m it otherwise keeps from buoys, but still keeps clear of rocks). Crashes come from the physics, as for the player: running wide into a rock, bumping in a pack.

The mistakes are seeded from the rider's seed plus a draw from `Race._mistake_rng`, itself seeded with `randi()` first thing in `Race._ready()`, so every race differs but a gdh replay with the same `--seed` repeats. Its own generator keeps anything else the race makes from changing them: a weather's rain is a `GPUParticles3D`, which takes a seed from the global generator when it is made, and drawn from that generator the riders' mistakes differed with and without rain. Now the same seed rides the same race in any weather whose waves are the same.

## How they do

Every course with four computer riders on seeds 1–3 (84 rider races): no crashes, 38 misses in calm water and 37 in the storm (30 and 42 before the ramps were on the line, issue #74: the runs vary that much with any change to the line). Before issue #66 they crashed 2 times in calm water and 4 in the storm. See [Testing](Testing) for the test.

`-- --watch` lets the computer ride the player's craft too, to watch a whole field.
