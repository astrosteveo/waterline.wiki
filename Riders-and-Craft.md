# Riders and craft

A rider and a craft are separate, so any rider can ride any craft. See also [Jet ski](Jet-Ski) for the tuning they scale and [Craft and hull scenes](Craft-and-Hull-Scenes) for a craft's shape and model.

## Profiles

`CraftProfile` (`craft/*.tres`) holds a craft's id, name, one-line description, scene, base `JetSkiTuning` and four stats. `RiderProfile` (`riders/*.tres`) holds a rider's name, a one-line description, body and gear (`model`, below), colours (including the hull's bottom, so riders tell apart from behind), a weight, a default craft and the computer skill. A racer's tuning is built in two steps (`CraftProfile.tuning_for(rider)`), the craft's stats first, then the rider's weight:

- `CraftProfile.tuned(base)`, the stats. **Top speed s, acceleration a:** thrust × a, linear drag × a/s, quadratic drag × a/s². Top speed solves thrust = linear·v + quadratic·v², so a keeps it and s scales it; a scales the push from a standstill. **Handling h:** turn rates, yaw response and yaw acceleration × h. **Grip g:** `grip_g` and `grip_rate` × g; a computer rider counts on `cornering × g` in the turns.
- `RiderProfile.tuned(base)`, the weight: every force that scales with the body (thrust, drag, buoyancy, damping, torques) scales with the mass too, so the weight changes collisions (who pushes whom), not the ride.

The computer rides each rider's default craft. The player rides `Game.player_craft`, which `Game.rider_chosen` sets to the rider's default craft and `Game.craft_chosen` (the craft select screen) to the craft chosen; `-- --craft ID` picks another (`Game.craft_named`). `Race.player_craft` and `RacerState.craft_profile` hold the craft in a race. Each racer spawns on its craft's scene (`CraftProfile.scene`); `Race.craft_scene` (`jetski/jetski.tscn`) is the fallback.

## The four craft

| Craft | Default for | Top speed | Accel. | Handling | Grip | Character |
|---|---|---|---|---|---|---|
| Tradewind | Marina (300 kg) | 1.00 | 1.00 | 1.00 | 1.00 | the base craft |
| Swordfish | Koa (330 kg) | 1.035 | 0.86 | 0.92 | 1.00 | fast once going, slow to get there and to turn |
| Petrel | Ines (280 kg) | 0.985 | 1.04 | 1.12 | 1.10 | tightest turns, holds the line, lowest top speed |
| Skipjack | Dax (290 kg) | 1.00 | 1.14 | 1.04 | 0.88 | quickest off the mark, slides in turns |

Each craft has a hull of its own whose shape shows its character (Swordfish long and narrow, Skipjack short and wide, Petrel a deep vee); see [Craft and hull scenes](Craft-and-Hull-Scenes#the-four-craft-hulls). The stats, not the shapes, set how they ride.

Computer skill: Koa 0.9, Ines 0.8, Dax 0.7 (Marina is the default player rider). See [Computer riders](Computer-Riders).

Measured on flat water, each rider on their default craft (`test/tools/rider_bench.py --flat`, repeatable to 0.01 s; `--craft ID` puts every rider on one craft):

| Rider | 0–40 km/h | 0–50 km/h | Top speed | Full-lock U-turn from top speed | Most slip | Speed after |
|---|---|---|---|---|---|---|
| Marina | 1.95 s | 2.98 s | 58.2 km/h | 2.63 s | 8.5° | 49.6 km/h |
| Koa | 2.20 s | 3.28 s | 60.1 km/h | 2.87 s | 5.8° | 53.3 km/h |
| Ines | 1.90 s | 2.93 s | 57.4 km/h | 2.37 s | 8.1° | 48.9 km/h |
| Dax | 1.72 s | 2.62 s | 58.3 km/h | 2.40 s | 29.4° | 38.5 km/h |

On waves the same runs vary by about 0.2 s between repeats (the craft meets different swells), so compare riders on flat water.

**On the courses.** Each rider alone on their own craft, driven by the computer at skill 1.0 for 3 laps (so only the craft differ), behind the fastest:

| Course | Swordfish | Tradewind | Skipjack | Petrel |
|---|---|---|---|---|
| Gull Cove | +0.3% | +0.5% | +0.9% | fastest |
| Whitecap Point | +0.1% | +0.1% | fastest | +0.1% |
| Lantern Harbor | fastest | +1.8% | +1.3% | +2.4% |
| Ebb Reef | +0.4% | +0.5% | +1.7% | fastest |

Each craft has a course it suits: the Swordfish the long straights of Lantern Harbor, the Petrel the turns of Gull Cove and Ebb Reef. Before issue #73 the Swordfish (top speed 1.06) was 3.4% ahead on Lantern Harbor and the Petrel (0.96, acceleration 1.00) the slowest everywhere, so Koa won every computer race there, about 5 s ahead. At their own skills Koa (0.9, the best rider) is still a little quicker alone, by 0–1.3% and 2.6% on Lantern Harbor; in the pack the winners vary from course to course and seed to seed.

## The riders' bodies

Each rider has a body and gear of their own, built by [kiln](https://github.com/astrosteveo/waterline/blob/main/pipeline/README.md) from a recipe in `art/models/riders/`: `_rider.py` builds a rider from its build and gear (`Rider`), and `marina.py`, `koa.py`, `ines.py` and `dax.py` each set their own. `RiderProfile.model` points at the built `assets/models/riders/<id>.glb`, and `RiderProfile.dress(model)` puts it on a `JetSkiModel` (`rider_scene`) and paints the craft and the gear in the rider's colours. A `JetSkiModel` with no rider set draws Marina.

| Rider | Build | Gear |
|---|---|---|
| Marina | the base: shoulders 0.42 m apart; thighs 0.44 m, shins 0.47 m (to the sole), upper arms 0.34 m, forearms 0.33 m (to the grip) | full-face helmet and visor, a vest with two straps |
| Koa | broad: shoulders 0.47 m apart, back and limbs 4% longer, limbs and body 16% thicker | full-face helmet, a bulky vest with three straps and a high collar |
| Ines | slight: shoulders 0.38 m apart, back and limbs 4% shorter, 13% thinner | open-face helmet, goggles and a ponytail, a slim vest with one strap |
| Dax | wiry: shoulders 0.4 m apart, 6% thinner | full-face helmet with a motocross peak, a shorty wetsuit (bare forearms and shins), a vest with two straps |

About 2,200 to 2,500 triangles each.

**Parts.** A rider scene is skinned: a `Skeleton3D` with a bone for each part, named as the part, which `JetSkiModel` poses from code, and the meshes skinned to the bones (under the rider's node as `Rider/Skeleton`; a part's own mesh is named for it with `Mesh` after, as `TorsoMesh`). `Torso` (the suit from the seat to the neck, the vest and straps) and `Head` (neck, helmet, visor, goggles, hair) turn with the spine. `ThighLeft`, `ShinLeft`, `UpperArmLeft` and `ForearmLeft` (and Right) each run from one joint to the next. `BootLeft` and `GloveLeft` (and Right) sit at the foot and the hand. `KneeBendLeft` and `ElbowBendLeft` (and Right) sit at the knee and the elbow, turned halfway between the limbs meeting there. A limb's skin blends into the next part's bone over a few centimetres either side of a joint (`BLEND` in `_rider.py`), so the suit bends round the joint instead of meeting the next part at a seam; at a knee or elbow it blends through the bend bone, which keeps a straightened knee its width (blended straight from thigh to shin, a 90° turn would narrow it to 71%). `JetSkiModel.rider_part()` gives where the game has moved a part. Markers named `Pelvis`, `HipLeft`, `KneeLeft`, `FootLeft`, `ShoulderLeft`, `ElbowLeft` and `HandLeft` (and Right) mark the joints as built. The recipe builds the rider seated in the riding pose on the Tradewind with the controls centred, the pelvis 0.1 m above the seat, by the same rules as `JetSkiModel._riding_joints()` (the knees and elbows placed by limb length, below), so a rider on the Tradewind draws exactly as built; `riders_kiln` checks it (`built_pose_error()` in the preview scene), so changing the rules on one side alone fails it. The model takes the rider's hip and shoulder width, the length of the back and of each limb, and each part's place on its joints from the markers.

**Posing.** The pose is a set of joints: the hands on the grips (0.33 m either side of the `Handlebar` marker), the feet on the footrests, the spine tipping about the pelvis with the lean and into the turn. The knees and elbows are placed by limb length (two-bone IK, `JetSkiModel._bend`, and `_bend` in the recipe), the knees bent forward and out, the elbows out, down and back, so each modelled limb keeps its length in every pose. The code-built boxes stretched freely between joints placed by fixed offsets; modelled arms posed that way would have shrunk to two thirds of their length in the thrown, swimming and handstand poses. When the joints are further apart than a limb reaches (a far handlebar), the limb is straight and its bone stretched evenly. The thrown and swimming poses' hand and foot offsets scale with the rider's arm and leg length (`POSE_ARM`, `POSE_LEG`), so they reach a little short of a straight limb, and the handstand stands the shoulders over the bar with the arms nearly straight. Off the craft the back stands up straight (the riding pose leans it 27° forward) and the boots keep their riding angle to the shins; on the craft the boots stand flat on the footrests.

**Sitting.** The rider sits on the seat: the `Seat` marker, where the pelvis goes, is 0.1 m above the seat's top, about where a seated person's hip joints are, so the thighs lie on the seat and the knees bend to put the feet in the footwells (about 64° at the knee on the Tradewind). The pelvis never goes below the seat: a forward lean slides it 6 cm forward, in the air it rises 8 cm off the seat, ready for the landing, and in a roll, flip or spin it sits back down with the knees tucked up. The limbs' set lengths reach the handlebar of every craft with the elbows bent (Ines on the Swordfish's far bar comes closest to straight).

**Paint.** Materials named `Suit...`, `Vest...` and `Helmet...` are painted the rider's suit, vest and helmet colour times their own: white takes the colour, and the light grey `SuitShade` on the shins and forearms a darker shade of the suit. Skin, hair, visor, straps, gloves and boots keep their own colours. Each material is copied and given the alpha-hash fade or the ghost look, as the hull's are.

`JetSkiModel.rider_joint(name)` gives where a joint is drawn in the world (`pelvis`, `hand_l`, `foot_r` and so on), for tests.

![The four riders on their own craft (left to right Dax, Ines, Koa and Marina), and Marina behind them in each pose](https://raw.githubusercontent.com/astrosteveo/waterline/main/docs/screenshots/riders.png)

## The select screens

**Rider select** (`menus/rider_select.tscn`): the riders down the left (focus moves with ui_up/ui_down, the list wraps, the mouse works too), the focused rider on their default craft floating on Gull Cove in the middle with the camera circling it, and a panel on the right with the name, the line and the weight, the one thing the rider still changes (a `StatBar`: 3 at 300 kg, a point per 15 kg, half steps, `RiderProfile.weight_rating`). ui_accept sets `Game.player_rider`, sets `Game.player_craft` to the rider's default craft and opens the craft select.

**Craft select** (`menus/craft_select.tscn`): the same layout for the four craft. The focused craft floats on the water in the chosen rider's colours, and the panel shows its name, its line, "KOA'S OWN CRAFT" when it is the rider's default, and its four stat bars (3 is the base craft, a point per 7%, half steps, `CraftProfile.rating`). The craft in `Game.player_craft` has the focus first. In a championship a panel under the list shows the next race and its forecast (see [Weather](Weather)). ui_accept sets `Game.player_craft` and opens the course select (in a championship, the next race); ui_cancel goes back.

Both screens extend `CraftShowcase` (`menus/craft_showcase.gd`), which holds the backdrop, the circling camera, the craft on the water and the list and panel layout.

## Tests

`riders_kiln` on `test/craft/rider_preview.tscn` (the four riders on their own craft; Marina steering hard, thrown, swimming, climbing on and in a handstand; and the four riders on the Tradewind with the controls centred): each rider's own body, colours and gear, Koa 9.4 cm broader at the shoulders than Ines, each craft scene's `Seat` where its hull's `SeatMarker` is, each rider on the Tradewind seated exactly as built, the boots flat while riding, and every limb its built length in every pose. `riders_select` (the stats shown per rider, the list wrapping, racing as Ines against the other three with Ines's handling and weight, the computer riders on their own stats), `craft_select`, and `ghost_chosen_craft` (see [Game modes](Game-Modes)).
