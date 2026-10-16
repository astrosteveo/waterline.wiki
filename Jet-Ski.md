# Jet ski

How a craft moves on the water, how the chase camera follows it, and why the tuning numbers are what they are. See also [Crashes and stunts](Crashes-and-Stunts), [Craft and hull scenes](Craft-and-Hull-Scenes) and [Riders and craft](Riders-and-Craft).

## Physics

`JetSki` (`jetski/jetski.gd`) is a `RigidBody3D` whose forces are all added in `_integrate_forces`, with its own damping (Godot's default damping is replaced with 0). Local frame: -Z forward, +X right, origin on the keel at mid-length. The physics ticks at 60 Hz with physics interpolation on; the camera and the water follow the interpolated transforms, so motion is smooth on high-refresh screens. Each tick:

1. **Hull points.** The `Marker3D` children of `HullPoints` (8 on the base craft: bow, three pairs along the sides, stern) each sample the water. A submerged point pushes along the wave normal with `buoyancy_stiffness * depth` (capped at `max_point_depth`), and the water resists the point's motion through the surface: `water_damping * speed + slam_damping * speed²` pressing in, `water_damping * release_share * speed` coming out. Damping fades in over the first `wet_depth` of depth. Pushing along the normal is what lets a wave face push the craft sideways or back.
2. **The frame on the water.** Forward and right are the hull's axes projected onto the average wet normal; speeds are measured relative to the water's orbital velocity, so waves carry the craft.
3. **Thrust** along that forward direction, scaled by how deep the rear (intake) points are: no water at the intake, no thrust. It also lifts the bow a little (`thrust_pitch_lever`). The race's power level multiplies it (see [Races](Races)). With the reverse bucket down the jet pushes back instead (see Reverse below).
4. **Drag** along the hull (linear + quadratic), more when the hull is deep and up to 8 times as much backing up under reverse (the transom pushes the water), and **planing lift** that grows with speed².
5. **Grip:** a sideways force that cancels sideways speed at `grip_rate`, capped at `grip_g`. Past the cap the craft slides (`sliding`).
6. **Steering** drives the yaw rate toward `steer * turn rate` (the turn rate falls from `turn_rate_low` to `turn_rate_high` with speed; with the throttle off only `coast_steer` of it is left). A slip limit stops the nose rotating further once the slip angle passes `slip_limit`, so a slide can't become a spin. A roll torque banks the craft into the turn.
7. **Lean** pitches the craft on the water, fading out at `lean_forward_max_pitch` / `lean_back_max_pitch` relative to the water, with a stiff push back past them so it can't stand on its tail. Forward lean multiplies grip, turn rate and drag up (nose dug in); back lean multiplies them down. Full steer + forward lean at speed is **carving**: more turn and grip, more drag (`carving` flag; the spray and wake use it).
8. **Air:** with no hull point wet, lean sets a pitch rate (fading in over the first `air_control_delay` of air time, and stopping at `air_pitch_limit` from the horizon), steer sets a yaw rate about the vertical, and the roll levels out toward a small bank into the turn. Water and air control blend by how much of the hull is wet.
9. **Crashes and stunts:** see [Crashes and stunts](Crashes-and-Stunts).

Controls come in through `JetSki.controls` (`RiderControls`: throttle, reverse, steer, lean). `PlayerInput` fills them from the Input Map (keyboard steer and lean ease in over 0.12–0.15 s); a computer rider's `AIDriver` fills them the same way. The model (`jetski/model/jetski_model.tscn`) is only visual: the physics never reads it, and any Node3D scene can replace it. If it has `set_pose(steer, lean, throttle, airborne)`, the craft calls it every frame, and if it has a `seat` property, the craft sets it from its `Seat` marker in `_ready`.

## Reverse

As on a real jet ski, reverse is a bucket that drops over the nozzle and turns the jet forward (issue #72; the `reverse` action, L or the left trigger).

- **The lever sets the engine.** While reverse is held, the jet runs at the lever's strength whatever the throttle, and `JetSki.bucket` drops over the nozzle in 0.35 s (`bucket_time`). The jet's push blends from forward through nothing to `reverse_share` (35%) backwards as it drops, and the power meter only helps forward.
- **Backing up** tops out at about 2.1 m/s (7.5 km/h): going backwards with the bucket down the drag is 8 times as much (`backward_drag_multiplier`, scaled by the bucket), since the flat transom pushes the water and the hull can't plane. A craft the waves nudge backwards without reverse keeps its usual drag: applying the extra drag then too changed the computer riders' races enough to tip a latent pile-up on Gull Cove Swell (issue #88).
- **Braking.** Held while moving forward, the reverse jet brakes: from 54 km/h to 7 km/h takes 2.8 s and 26 m, against 8.9 s and 55 m coasting.
- **Steering in reverse** turns the stern the way the bars point, so the nose turns against them, at 60% of the forward rate (`reverse_steer`): steer right in reverse and the nose swings left.
- **Pushing off a beach.** A craft resting on something solid with its intake dry and nearly stopped (`JetSki.beached`) can't drive: no water, no jet. Holding reverse, the rider shoves it backwards at up to 1.2 m/s (`push_speed`) with up to 1,800 N (`push_force`; the hull's friction on sand is about 750 N) until it floats. On the free ride's 15° beaches the hull's friction (0.25) lets a beached craft slide back into the water by itself; on flatter sand it stays until pushed. Course walls keep racers out of water shallower than 2.5 m, so this happens off course.

The `jetski_reverse` and `jetski_push_off` scenarios check these; `settings_new_action` checks that a settings file saved before reverse existed still loads, with reverse on its default keys.

## Chase camera

`ChaseCamera` (`cameras/chase_camera.gd`) follows from 6.4 m behind and 2.4 m above, turning toward a heading that blends the nose with the direction of travel, with separate lags for yaw (3.5/s), height (2.5/s, or 0.8/s while the craft is in the air, so a jump shows as the craft rising in the frame) and position (12/s). After smoothing it enforces two hard limits: at least 0.9 m above the water under it, and high enough that the line of sight to the craft clears the water by 0.3 m at three points. A ray cast pulls it in front of islands and rocks (physics layer 1). Another craft that comes between them fades out instead, so the camera doesn't jump: a craft whose middle is within 1.2 m of the line of sight, and at least 1 m nearer than the followed craft, is hidden 75% (`JetSkiModel.fade`, fading at 5 per second), and fades less up to 2 m away. The fade is an alpha-hash dither in the opaque pass, so a faded craft can't sort behind the water; every non-ghost craft material uses alpha hash, opaque until it fades (issue #71, the `camera_occluder` scenario). FOV widens from 70° to 79° with speed. While the rider is off the craft it looks between the craft and the rider (`JetSki.camera_focus()`).

Measured: lowest height above the water 1.58–1.98 m on the rolling swell, and exactly the 0.9 m limit on waves scaled ×2. Tracking the craft's screen position through straights, turns and jumps: median movement under 1 px a frame.

## Tuning

Every number is in `JetSkiTuning` (`jetski/jetski_tuning.gd`); the base values are in `jetski/tuning/default.tres`. A craft's stats and a rider's weight scale them (see [Riders and craft](Riders-and-Craft)). They are exported so they can be changed while the game runs.

| Group | Values | Why |
|---|---|---|
| Body | mass 300 kg, centre of mass (0, 0.32, 0.12), inertia (170, 190, 50) kg m² | A craft plus rider; inertia of a 3 m × 1.1 m × 1 m box with the mass near the middle. |
| Buoyancy | stiffness 3100 N/m per point, max depth 0.45 m | Floats the hull about 12 cm deep at rest; bob frequency about 1.4 Hz. |
| Water damping | 600 N/(m/s) both ways (×0.7 coming out), slam 45 N/(m/s)² | With damping only on the way in, landings bounced like a trampoline (−4 m/s in, +3 m/s out, airborne 33% of a crossing run). Damping both ways (close to critical) fixed it: airborne 9%. |
| Planing lift | 2.5 N/(m/s)² | 4.5 lifted the hull so high that it skipped off every crest. |
| Engine | thrust 2400 N, response 6/s | 0 to 49 km/h in 4 s; top speed about 57–59 km/h on the rolling swell. |
| Reverse | 35% of the thrust backwards, bucket 0.35 s, steering 60% and turned round, drag ×8 backwards, push off 1.2 m/s with up to 1,800 N | Backs up at a jog (7.5 km/h) and brakes hard, as a reverse bucket does; the push beats sand friction (about 750 N) with room for a slope. |
| Drag | 30 N/(m/s) + 6.1 N/(m/s)², ×1.6 when deep | Sets the top speed with the thrust; off the throttle the craft slows from 42 to 7 km/h in 3 s. |
| Turn rate | 1.6 rad/s low speed, 1.15 rad/s at 17.5 m/s | A U-turn at full speed takes about 2.5 s, as in the original. 1.3 rad/s turned too fast. |
| Grip | rate 12/s, limit 1.9 g, slip limit 28° | A neutral full-lock turn at speed sits right at the limit with 6–10° of slip; back lean slides (up to 26°). |
| Bank | 20° target, 9000 N m/rad, roll damping 600 | Lower stiffness only reached 5–8° against the buoyancy's roll resistance; now 10–15° in hard turns, with no wobble. |
| Lean | 900 N m, limits 10° nose-down / 15° nose-up | Without limits, holding lean back stood the craft on its tail (66°) and lean forward buried the nose. |
| Lean effects | forward: grip ×1.35, turn ×1.3, drag ×1.15; back: ×0.75, ×0.8, ×0.95 | Forward lean turns tighter and costs speed; back lean lifts the nose and slides more. |
| Carving | steer ≥ 0.8, lean ≥ 0.5, ≥ 7 m/s: turn ×1.25, grip ×1.2, drag ×1.2 | About 125°/s; a carved U-turn takes about 1.5 s and costs about 30% of the speed. |
| Air | pitch 1.4 rad/s (limit 50°), yaw 0.6 rad/s about the vertical, response 4/s | Enough to level the nose for a landing; 2 rad/s let a held lean flip the nose to −64°. |
| Air control delay | 0.35 s | The lean's air pitch fades in over this much air time, so a hop while carving with a forward lean keeps the nose above −16° (it dived to −38°). |
| Air roll | level toward 10° × steer, stiffness 12/s², damping 5/s | Without it, a turn that launched off a swell kept rolling to 46–80° and landed on its side; now under 26° in the air and 14° at touchdown. |

## How it rides

Measured on `levels/open_water.tscn` (rolling swell), 20 s at full throttle:

| Run | Average / top speed | Airborne | Jumps (≥ 0.4 s) | Longest air | Highest |
|---|---|---|---|---|---|
| Across the swells | 52.8 / 59.9 km/h | 11% | 8 (0) | 0.33 s | 0.24 m |
| Head-on into the steep swell | 46.2 / 51.2 km/h | 30% | 14 (7) | 0.83 s | 1.17 m |
| With the swells | 50.0 / 58.9 km/h | 0% | 0 | | |

Full-lock turns from 54 km/h over 2.5 s: neutral 68°/s (171°, path radius about 12 m, ends at 43 km/h, slides at the grip limit with up to 22° slip); forward lean carves at 122°/s (304°, radius about 5 m, ends at 26 km/h); back lean 64°/s with the most sliding (26° slip). Steering changes the yaw rate within 1 frame of the input. On waves ×1.5, touchdowns at up to −8 m/s sink the hull about 0.45 m and it rides on up the next face with no rebound; waves ×2 (3.5 m swells) stay stable, with jumps up to 5.4 m.

`levels/open_water.tscn -- --demo` rides a fixed sequence of controls by itself (`DemoDriver`), and F3 shows `DebugHud`'s readout. `RideRecorder` (`debug/`) collects ride statistics: airborne share, jumps, speeds.

## Rough edges

- Holding a turn through a long jump yaws the craft in the air, so it can land with 40–50° of slip and slide. Such a landing is untidy and costs speed, which is intended.
- Off the throttle the craft slows quickly (42 to 7 km/h in 3 s). Real jet skis do, but it may feel abrupt; lower `linear_drag` if so.
