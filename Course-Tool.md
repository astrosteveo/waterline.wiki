# Course tool

`tools/courses/course_tool.py` lays out a course from a JSON spec and writes its scene, its `CourseInfo` and its menu map. Edit the spec and rerun the tool; never edit the scene or the `.course.tres`, which the tool overwrites. See also [Courses](Courses) and [Course conditions](Course-Conditions).

## Running it

```sh
python3 tools/courses/course_tool.py tools/courses/gull_cove.json --map out.png   # check the layout
python3 tools/courses/course_tool.py tools/courses/gull_cove.json --scene --thumb # write the course
```

The spec holds the course's id, name, conditions line and menu order, control points with half widths, buoys, ramps and rocks by course offset and lateral offset, and terrain islands. Each rock is drawn with a kiln rock model by its shape: a slab below 0.8 times as high as its radius, a boulder below 1.9, a pillar above, the two models of each shape taking turns (see [Scenery](Scenery)). The tool uses the same spline as the game, so offsets match. `--map` draws a top-down map (walls with the inside loops cut out, buoys with a tick toward their passing side, ramps, rocks, islands and shallows) and circles every wall point that lies over water shallower than 2.5 m. `--scene` writes the course scene and its `CourseInfo` (`levels/<id>.course.tres`: menu order, id, name, conditions line, scene path, map and weathers). `--thumb` draws the menu map (`levels/<id>_map.png`), which the course select screen shows.

Other spec keys: `props` (pier, lamp and building entries with their properties; a building's `model` names one of kiln's harbour buildings), `palm_spacing` (how far apart palm trees grow on the islands; none without it), `lit_buoys`, `water` (shader overrides), `lap_levels` (the tide per lap), `ramp_bottom` (deeper ramps at the same slope), `wall_depth` (the map's depth check), `weathers` (the weathers the course can have; empty or missing: every weather), `versions` and `variants` (below).

## Adding a course

No code change is needed: copy a spec, give it a new `id`, `name`, `scene`, `root` and `order`, and run `course_tool.py SPEC --scene --thumb`. `Game` loads every `*.course.tres` in `res://levels/` at startup (`Game.find_courses()`, with `ResourceLoader.list_directory()`, which lists the original file names in exported builds too) and sorts them by `order`, then by id. The menus list them in that order; a championship races the courses its cup lists (`res://cups/`). The four layouts are 1 (Gull Cove) to 4 (Ebb Reef). Race a new course with the every-course test (see [Testing](Testing)) before shipping it.

The course select's list holds any number of courses: up to seven show whole, and with more it scrolls and shows six and a half rows, so the cut-off one says the list goes on.

## Reversed and mirrored versions

`course_tool.py SPEC --reverse` (or `--mirror`, or both) lays out another version of the course from the same spec and writes it as a separate course with its own id, name, scene, menu map and `CourseInfo` (`gull_cove_reverse`, "Gull Cove Reverse"):

- **Reverse:** the control points run the other way from the same start line, and each offset `s` becomes `length - s`.
- **Mirror:** x is negated in the control points, the start, rocks, islands and props, props turn the other way, and the sun's yaw is mirrored so the light falls the same way on the scenery.
- Either one alone negates every lateral offset and swaps red and yellow buoys, because the side the racer keeps each buoy on flips with the direction of travel; both together leave them as they are. Every buoy and ramp stays where it was in the world.
- A version's order is the layout's plus 100 (reverse), 200 (mirror) or 300 (both), so versions come after the four layouts in the menus. Its conditions line starts with "Reversed." or "Mirrored.". A spec's `versions` entry (`{"reverse": {"order": 5, "conditions": "..."}}`) overrides any of a version's keys.
- Ramps face along the course, so they turn round with it, and a ramp's landing ends up where its approach used to be: race each version with the every-course test before shipping it.

Gull Cove ships reversed and mirrored. Neither is in a cup yet.

## Other conditions

A spec's `variants` entry ships the same scene in other conditions as courses of their own. `--scene` writes each as a `CourseInfo` (`levels/<id>_<key>.course.tres`) that points at the course's scene and menu map and sets `overrides`. `--reverse` and `--mirror` drop the variants. See [Course conditions](Course-Conditions) for the keys and an example.
