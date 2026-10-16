# Scenery

How the courses' scenery is drawn: models and textures built by [kiln](https://github.com/astrosteveo/waterline/blob/main/pipeline/README.md) from the recipes in `art/`, fitted to the collision shapes the physics uses, and palm trees on the islands. See also [Courses](Courses) (how a course works) and [Course tool](Course-Tool) (where the scenery is placed).

![Gull Cove's rock stacks and palms, a buoy, Lantern Harbor's pier at night, and Whitecap Point's start](https://raw.githubusercontent.com/astrosteveo/waterline/main/docs/screenshots/scenery.png)

## Models

Each piece of scenery is a script that builds its collision shape from its own numbers and draws a kiln model (its `model` export, kiln's by default) as an internal child named `Model`. `SceneryModel` (`environment/scenery_model.gd`) adds the model and repaints its materials by name, for the pieces that take colours of their own.

| Piece | Recipe (`art/models/`) | Script | How the model fits |
|---|---|---|---|
| Buoy | `course/buoy.py` | `course/buoy.gd` | Built 0.75 m across at the water line with its lamp 2.3 m up, stretched to `radius` and `height`. Its Paint material takes the buoy's colour (red or yellow) and flashes when a racer passes; its white band stays white; its Lamp glows in the buoy's colour on night courses. |
| Ramp | `course/ramp.py` | `course/ramp.gd` | The model's slope is the default collision wedge: 7 m wide, rising from 2 m under the water to a 1.8 m lip over 12 m. A ramp of another size stretches it so the slope runs from the ramp's front edge to its lip (Ebb Reef's 19 m ramps); a stretched wedge's slope stays flat, so it lies on the collision shape. |
| Start gate | `course/start_gate.py` | `course/start_gate.gd` | Built 46 m across and 13 m high. The pylons (`PylonLeft`, `PylonRight`, their origins at their feet 4 m under the water) move to either side of `span` and stretch to `height`; the banner moves to the top and stretches across. The name on the banner is a `Label3D`. |
| Rocks | `rocks/`: `boulder_a`, `boulder_b`, `slab_a`, `slab_b`, `pillar_a`, `pillar_b` | `environment/rock.gd` | Each model fills -1 to 1 across. The rock turns it by `rock_seed` and fits it to `radius` across and `radius * height_scale` up; its collision shape is the convex hull of what's drawn. The course tool gives a rock below 0.8 times as high as its radius a slab, below 1.9 a boulder, and above that a pillar, the two of each shape taking turns. |
| Pier | `harbor/pier.py` | `environment/pier.gd` | Built 30 m long and 4 m wide with its deck 1.75 m up and its piles 6 m down, stretched to the pier's size. The collision box, solid from the seabed to the deck, and the lamps are the script's. |
| Lamp post | `harbor/lamp_post.py` | `environment/lamp_post.gd` | Built 4.5 m to the top of the post, scaled to `height`. The glass (Lamp) glows in `light_color`; the light goes at the `Light` marker in the lantern. |
| Harbour buildings | `harbor/`: `boathouse`, `house_square`, `house_tall`, `office`, `shed`, `warehouse` | `environment/harbor_building.gd` | Drawn as built; the spec names each building's model. Wall and Roof take `wall_color` and `roof_color`; Window panes glow `window_glow` at night, WindowDark panes stay dark. |
| Palm trees | `plants/`: `palm_a`, `palm_b`, `palm_c` | `environment/terrain.gd` | See [Palms](#palms). |
| Crate | `props/crate.py` | `props/crate.tscn` | 1 m on a side, as its collision box. |

Stunt rings are still a code-built torus; a child named `Model` replaces it.

Every collision shape but a rock's is built from the same numbers as before the models came, so the racing lines, ramp launches and pier walls didn't move. A rock's collision now wraps its model, inside the box of its radius and height: about the size of the old lumpy sphere, and the computer riders keep the same distance from it (`Rock.avoid_radius()`, 1.44 times the radius).

## Textures

`art/textures/` holds four texture recipes, which kiln bakes into tiling albedo, normal and roughness maps in `godot/assets/textures/`: `sand` and `grass` (4 m a tile), `rock` (4 m) and `wood` (2 m).

- **The terrain** (`environment/terrain.gdshader`, `terrain.gdshaderinc`, `materials/terrain.tres`) is drawn in sand, grass and rock. Each grid point's vertex colour says what it is made of, from its height and the slope round it (red sand, green grass, blue rock, and alpha how deep a seabed point lies), so the textures blend across a cell while the faces stay flat-shaded (near the water's edge the cells are split finer and shaded smooth: see [Shallows](#shallows)). Sand and grass are mapped from straight above in world space, rock from all three sides so cliffs don't smear; the normal maps tilt the face normals. The brightness wobbles over tens of metres (the textures sampled large) so the tiles don't line up in rows, and the deep seabed shades darker. The deep seabed's surface (below 2 m) uses `terrain_deep.gdshader`, the same look without receiving shadows.
- **Rock, Wood and WoodDark** are StandardMaterial3Ds in `environment/materials/`, mapped triplanar: rock in world space, so a stretched rock's texture isn't stretched, and wood in the object's space, so the grain runs along a pier or a crate. A model's materials with these names are swapped for them when Godot imports it: its `.glb.import` remaps them (`_subresources`, "use external"), so the game needs no code for them and kiln's rebuilds keep them. A new model with one of these materials needs the same lines in its `.import` file.

Before, the terrain was coloured by vertex colours alone, and the sand, buoy and crate generated by another tool (`assets/generated/`) were in the project but unused; they are gone.

## Shallows

The terrain is a 4 m grid of flat-shaded triangles (`Terrain.cells`), which suits the islands' low-poly look but showed through the water as straight facets: a shoal drew as a patchwork of flat triangles, and a shoreline as 4 m straight segments. Cells whose ground reaches between 8 m deep and 1.6 m up (`Terrain.shallow_lowest`, `shallow_highest`) are split into 4 by 4 cells of 1 m (`shallow_subdivisions`), with heights from the terrain's own height function and normals from its slope, so they shade smooth. Their makeup blends from the big cell's corners, as across an unsplit cell (worked out from each small cell's own height and slope, sand gave way to grass in 1 m steps). The land above and the deep seabed stay on the 4 m grid. Where a split cell meets an unsplit one, the split cell's points along their shared edge lie on the unsplit cell's straight edge, and the unsplit triangle there is fanned from its middle through them, in its own plane, so there are no cracks and the unsplit cell keeps its shape.

The collision is built from the same mesh, so near the shores the ground the craft touch is within 6 cm of the terrain's height (`Terrain.height_at`), where the 4 m grid was up to 0.45 to 0.68 m off. The course walls' depth check reads `height_at`, not the mesh, so it is unchanged. About 4% of Gull Cove's cells are split: its terrain has 317,000 vertices instead of 184,000 and builds in about 0.18 s instead of 0.1 s (most cells, with no split cell beside them, are written out in `_build()` rather than through `_add_cell()`, whose calls doubled the time; and an island's coast noise is skipped where it can't reach).

A straight boundary that still shows through the water beside an island is the underwater hill's silhouette, where the view past it reaches the far sea floor, not a facet: splitting down to 14 m deep doesn't change it.

![Ebb Reef's reef before and after: a flat triangle of sand and a straight-edged shoal, then a rounded sandbar](https://raw.githubusercontent.com/astrosteveo/waterline/main/docs/screenshots/shallows.png)

## Palms

`Terrain.palm_spacing` (the spec's `palm_spacing`: Gull Cove 11 m, Ebb Reef 14 m, Whitecap Point 15 m; none at Lantern Harbor, where they would grow through the town) scatters palm trees: one spot per square of that size, jittered, kept where the ground is between 1.2 and 8 m up and slopes less than 0.3 (one minus the ground normal's height). Each spot picks one of the three palms, a turn and a size from 0.8 to 1.15, and sinks 0.3 m into the ground. Every spot draws the same random numbers kept or not, from a generator seeded with `Terrain.noise_seed`, so the palms stay put and changing one island doesn't move the palms on the others. Each palm model is one mesh, and all the palms of one model are one `MultiMeshInstance3D`, on visual layer 2, which the shore map leaves out, so a crown hanging over the water isn't taken for a shore. Palms have no collision: a craft never reaches them.

## Tests

`scenery_kiln` starts `test/scenery_preview.tscn` (a course and a free camera: `-- --course id`, `show_course(id)`, `view(offset, height, back, lateral)` and `look(from, at)`, for screenshots too) and checks Gull Cove's buoys, ramps, start gate and rocks draw kiln's models; the buoys' paint and flash; that a ramp's model slope lies on its collision shape, on Gull Cove and on Ebb Reef's deeper ramps; that a rock's collision fills its radius and height and Ebb Reef's hidden rocks still top out 0.66 m under the water; the terrain's textures and palms; the crate; Lantern Harbor's buildings, piers and lamps; and that the old generated assets are gone. `terrain_shallows` (`test/shallows_check.gd`) checks on every course, at points every 3.7 m where the ground is between 7 m deep and 1 m up, that a ray down finds the terrain's collision and that the ground lies within 6 cm of the terrain's height (the 4 m grid alone was over 30 cm off). The course scenarios and the every-course race (see [Testing](Testing)) check that the courses race as before.

## Rough edges

- Palms don't sway in the wind, and aren't solid.
