# Riders and craft

A rider and a craft are separate, so any rider can ride any craft. See also [Jet ski](Jet-Ski) for the tuning they scale and [Craft and hull scenes](Craft-and-Hull-Scenes) for a craft's shape and model.

## Profiles

`CraftProfile` (`craft/*.tres`) holds a craft's id, name, one-line description, scene, base `JetSkiTuning` and four stats. `RiderProfile` (`riders/*.tres`) holds a rider's name, a one-line description, colours (including the hull's bottom, so riders tell apart from behind), a weight, a default craft and the computer skill. A racer's tuning is built in two steps (`CraftProfile.tuning_for(rider)`), the craft's stats first, then the rider's weight:

- **`CraftProfile.tuned(base)`.** **Top speed s, acceleration a:** thrust × a, linear drag × a/s, quadratic drag × a/s². Top speed solves thrust = linear·v + quadratic·v², so a keeps it and s scales it; a scales the push from a standstill. **Handling h:** turn rates, yaw response and yaw acceleration × h. **Grip g:** `grip_g` and `grip_rate` × g; a computer rider counts on `cornering × g` in the turns.
- **`RiderProfile.tuned(base)`, the weight:** every force that scales with the body (thrust, drag, buoyancy, damping, torques) scales with the mass too, so the weight changes collisions (who pushes whom), not the ride.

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

Each craft has a course it suits: the Swordfish the long straights of Lantern Harbor, the Petrel the turns of Gull Cove and Ebb Reef. Before issue #73 the Swordfish (top speed 1.06) was 3.4% ahead on Lantern Harbor and the Petrel (0.96, acceleration 1.00) the slowest everywhere, so Koa won every computer race there, about 5 s ahead. At their own skills Koa (0.9, the best rider) is still a little quicker alone, by 0–1.3% and 2.6% on Lantern Harbor; in the pack the winners now vary from course to course and seed to seed.

## The select screens

**Rider select** (`menus/rider_select.tscn`): the riders down the left (focus moves with ui_up/ui_down, the list wraps, the mouse works too), the focused rider on their default craft floating on Gull Cove in the middle with the camera circling it, and a panel on the right with the name, the line and the weight, the one thing the rider still changes (a `StatBar`: 3 at 300 kg, a point per 15 kg, half steps, `RiderProfile.weight_rating`). ui_accept sets `Game.player_rider`, sets `Game.player_craft` to the rider's default craft and opens the craft select.

**Craft select** (`menus/craft_select.tscn`): the same layout for the four craft. The focused craft floats on the water in the chosen rider's colours, and the panel shows its name, its line, "KOA'S OWN CRAFT" when it is the rider's default, and its four stat bars (3 is the base craft, a point per 7%, half steps, `CraftProfile.rating`). The craft in `Game.player_craft` has the focus first. In a championship a panel under the list shows the next race and its forecast (see [Weather](Weather)). ui_accept sets `Game.player_craft` and opens the course select (in a championship, the next race); ui_cancel goes back.

Both screens extend `CraftShowcase` (`menus/craft_showcase.gd`), which holds the backdrop, the circling camera, the craft on the water and the list and panel layout.

## Tests

`riders_select` (the stats shown per rider, the list wrapping, racing as Ines against the other three with Ines's handling and weight, the computer riders on their own stats), `craft_select`, and `ghost_chosen_craft` (see [Game modes](Game-Modes)).
