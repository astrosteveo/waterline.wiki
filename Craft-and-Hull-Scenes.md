# Craft and hull scenes

How a craft of another shape or look is made without code: a craft scene sets the physics shape, a hull scene sets the drawn model. See also [Jet ski](Jet-Ski) and [Riders and craft](Riders-and-Craft).

## Craft scenes

A craft scene is `jetski/jetski.tscn` or an inherited scene of it. `JetSki` reads the craft's shape from the scene's nodes in `_ready`:

- `Collision`: the hull's box.
- `HullPoints`: the buoyancy points, any number of `Marker3D`. Those at least `intake_min_z` (0.5 m) behind the middle feed the jet.
- `Seat`: where the rider's pelvis sits (`JetSki.seat`): the model draws the seated rider here, a thrown rider leaves the craft from here and the climb back on ends here.
- `StuntPivot`: the point the model turns about in a roll, flip or spin (`JetSki.stunt_pivot`).
- `BoardingPoints`: its `Marker3D` children are where the swimming rider can climb on (`JetSki.boarding_points`); the rider swims to the nearest.

A scene without `Seat`, `StuntPivot` or `BoardingPoints` keeps the values `jetski.tscn` has (`JetSki.DEFAULT_SEAT` and so on). The craft passes its seat to the model (`JetSkiModel.seat`), so the drawn seat and the physics seat can't disagree. A `CraftProfile`'s `scene` points at its craft scene: each of the four craft has its own (`craft/<id>.tscn`, below).

**The long-hull example** (`craft/long_hull.tscn`, not in `Game.crafts`) is the base craft stretched by 30% along its length: a 3.5 m collision box instead of 2.7 m, buoyancy points from 1.63 m ahead of the middle to 1.69 m behind it (1.25 m and 1.3 m on the base craft), and the stern boarding point 2.1 m behind the middle instead of 1.7 m. The seat, stunt pivot, tuning and model stay the same. Measured on Whitecap Point, Marina alone on the computer driver for 3 laps:

| Driver | Craft | Airborne, 3 laps | Jumps (0.4 s or longer) | Race time |
|---|---|---|---|---|
| Skill 1.0 | base | 26.2% | 110 (51) | 2:58.80 |
| Skill 1.0 | long hull | 23.9% | 106 (45) | 2:58.57 |
| Skill 0.9, seed 11 | base | 25.0% | 115 (44) | 3:04.63 |
| Skill 0.9, seed 11 | long hull | 22.1% | 107 (37) | 3:03.51 |

The long hull spends about 3 percentage points less of the race in the air at the same lap times: its buoyancy points spread further apart, so it spans more of the short chop.

## Hull scenes

`JetSkiModel.hull_scene` draws any scene as the hull instead of the code-built one, and the rider (see [Riders and craft](Riders-and-Craft#the-riders-bodies)) rides it. A craft scene sets it on its `Model` node. The hull scene is in model space (-Z forward, +Y up, origin on the keel at mid-length) and marks where the rider holds on with named `Marker3D` nodes, found by name anywhere under its root:

- `Handlebar`: the steering pivot. It turns about its own Y axis with the steering (24° at full lock), and so does everything under it, so the handlebar's meshes go under it. The hands hold it 0.33 m either side along its X axis (`JetSkiModel.GRIP_SPREAD`).
- `FootLeft` and `FootRight`: the footrests.
- `BottomLine` and `TrimLine` (optional): the heights where the paint changes colour.

The hull scene has no seat: the rider sits at the craft's `Seat` marker. A hull scene without `Handlebar` or a foot marker logs a warning, and the rider uses the code-built hull's position for it.

**Paint.** Each StandardMaterial3D in the hull scene is replaced by `jetski/model/hull_paint.gdshader`, which copies the material's albedo, roughness, metallic, normal map and ambient occlusion, and paints the light grey and white parts of the albedo in the rider's colours: `bottom_color` below `BottomLine`, `trim_color` from there up to `TrimLine`, `hull_color` above. Dark and strongly coloured parts keep their own colour, and painted parts keep their shading. Light parts with a saturation up to about 0.3 count as grey, because a generated model's white is a little blue. A material that isn't a StandardMaterial3D isn't painted. The meshes go on visual layer 2, as the code-built parts do.

**Ghosts.** With `ghost` on, `hull_paint_ghost.gdshader` draws the same paint see-through (alpha 0.38 and a faint blue glow, as the code-built ghost), after the water (render priority 1), front faces only, and no part casts a shadow. The time-trial ghost draws the model of the craft that set the record (`GhostRider.model_of`), so the ghost of a craft with a hull scene shows that hull.

The model keeps its painted materials in `_hull_materials` so that a rebuild frees the old meshes before their materials; the other way round, the renderer reported `Parameter "material" is null`.

## The four craft hulls

Each craft's hull is built by [kiln](https://github.com/astrosteveo/waterline/blob/main/pipeline/README.md) from a recipe in `art/models/craft/`: `_jetski.py` builds a jet ski from its proportions (`JetSki`), and `tradewind.py`, `swordfish.py`, `petrel.py` and `skipjack.py` each set their own. The parts:

- **Hull:** lofted cross-sections from a flat transom to a pointed bow: a vee bottom, a chine lip, flared sides, a black rub rail and a dark deck, about 26 sections.
- **Hood:** a cowl from a steep back face at the seat, up to its peak under the handlebar, then down and wider over the bow deck.
- **Console and seat:** the seat's pedestal between the footwells and a crowned seat on it; footwell mats either side; a jet nozzle out of the transom.
- **Handlebar:** the bar, its clamp and two grips (0.33 m either side) under the `Handlebar` marker; the steering column below it doesn't turn.
- **Markers:** `Handlebar`, `FootLeft`, `FootRight` (in the footwells a little ahead of the pelvis), `BottomLine` (3 cm above the chine amidships), `TrimLine` (17 cm under the deck edge amidships), and `SeatMarker`, where the craft scene's `Seat` marker must be (`JetSki.seat_marker()`).

The hull, hood and the light parts are white, so they take the rider's colours: the bottom colour below the chine, a trim stripe, the hull colour above it and on the hood. The deck, console, seat, rub rail and handlebar keep their own dark colours. About 1,800 triangles each.

| Craft | Length × beam | Shape | Seat marker | Stern boarding |
|---|---|---|---|---|
| Tradewind | 2.95 × 1.14 m | the base: an 18° vee, a rounded bow | (0, 0.9, 0.417) | 1.7 m |
| Swordfish | 3.2 × 1.04 m | long, narrow and low: a fine bow, a 22° vee, a low hood | (0, 0.9, 0.517) | 1.85 m |
| Petrel | 2.9 × 1.12 m | a deep 25° vee, wide chine lips, flared sides, a high bow and hood | (0, 0.9, 0.41) | 1.7 m |
| Skipjack | 2.72 × 1.2 m | short and wide: a flat 13° bottom, small chines, a blunt bow, a tall hood | (0, 0.9, 0.33) | 1.61 m |

Each craft scene (`craft/<id>.tscn`) inherits `jetski/jetski.tscn` and sets the `Model` node's `hull_scene` to the `.glb` itself (the markers and handlebar are in it, so no wrapper scene is needed), the `Seat` marker 0.1 m above the seat's top (where a seated person's hip joints are, `SEAT_CLEARANCE`), and the stern boarding point 0.25 m past the transom. The collision box and buoyancy points are jetski.tscn's on all four, so the hulls don't change how the craft ride or bump: the stats do that. The drawn hulls reach up to 0.25 m past the 2.7 × 1.0 m box (the Swordfish's bow and stern, the Skipjack's sides). `uv run --project pipeline python art/models/craft/_jetski.py` prints each craft's Seat marker, and the hull model's `SeatMarker` is there too: `riders_kiln` fails if a craft scene's `Seat` isn't.

The shapes follow the stats only in looks. Collision boxes fitted to each hull were tried: they change how the pack bumps, so every race comes out differently, and on seed 2 Marina nose-dived landing on Koa's longer Swordfish. A hull that should ride or bump differently needs its collision box, buoyancy points or tuning changed and the every-course race run again.

![The four craft in Marina's colours on the craft select screen: Tradewind, Swordfish, Petrel, Skipjack](https://raw.githubusercontent.com/astrosteveo/waterline/main/docs/screenshots/craft_hulls.png)

## Giving a craft a model of its own

The easiest way is a kiln recipe: a new `JetSki(...)` in `art/models/craft/<id>.py`, built with `uv run --project pipeline kiln build models/craft/<id>`, then steps 3 and 4. By hand:

1. Make a scene with a Node3D root and the model under it, turned to face -Z, with its keel at y = 0 and the middle of its length at the origin.
2. Add the `Handlebar` marker with the handlebar's meshes under it, and the `FootLeft` and `FootRight` markers. Add `BottomLine` and `TrimLine` if the model should take the rider's colours; a model meant to be painted should be white or light grey where the paint goes.
3. Make an inherited scene of `jetski/jetski.tscn`, set its `Model` node's `hull_scene`, and move its `Seat` marker to about 0.1 m above the top of the seat. The editor draws the rider at that marker.
4. Point a `CraftProfile`'s `scene` at the new craft scene.

## Tests

- `craft_long_hull`: the crash checks on the long hull (`test/craft/race_long_hull.tscn`), and a rider swimming up from behind climbs on at the moved stern point.
- `craft_hull_scene` (26 checks, Koa on the Swordfish): Koa's own body, the pelvis at the seat, the hands at the grips (also with the bar turned), the feet on the footrests with the gloves and boots drawn there, Koa's three colours in the paint, the handstand holding the bars, and a thrown rider ending the climb within 5 cm of the seat.
- `craft_hull_ghost`: the ghost's shaders, render priority and shadows (the rider's too) on `test/craft/hull_preview.tscn` (the code-built hull, the Skipjack's hull in Dax's colours and as a ghost, side by side), and no engine errors for a model rebuilt in the frame it enters the tree.
- `craft_hull_time_trial`: a one-lap record on the Swordfish; the ghost on the retry draws the hull scene see-through, without shadows, with its rider at the `Seat` marker.
- `craft_scenes`: a test craft with a scene of its own races.

