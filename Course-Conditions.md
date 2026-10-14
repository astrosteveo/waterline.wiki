# Course conditions

A course can be raced in other conditions than its scene sets, without copying the scene: other waves, another sky, another water colour or another tide. Each such version is a course of its own in the menus, with its own records and ghost. Added in issue #21.

## How to use it

- **In a course spec (the usual way):** add a `variants` entry to the spec in `tools/courses/` and run `python3 tools/courses/course_tool.py tools/courses/<course>.json --scene`. For example, Gull Cove's spec has:

  ```json
  "variants": {
    "swell": {
      "name": "Gull Cove Swell",
      "order": 401,
      "conditions": "A swell rolls into the cove, a third higher than usual. ...",
      "waves": "res://water/presets/cove_swell.tres"
    }
  }
  ```

  The tool writes `levels/gull_cove_swell.course.tres`, a `CourseInfo` with the id `gull_cove_swell` that points at Gull Cove's scene and map. A variant can set `waves` (a `WaveSet`), `environment` (an `Environment`), `water` (water shader parameters, numbers or `[r, g, b]` colours) and `lap_levels`. The name and conditions line default to the course's, and the menu order to the course's plus 400. `--reverse` and `--mirror` drop the variants.
- **By hand:** set `CourseInfo.overrides` to a `CourseConditions` resource in the Inspector. Files the tool writes are overwritten the next time it runs, so prefer the spec.
- **From code:** `CourseConditions.apply_to(course)` sets the fields on a course scene. It works before the course enters the tree and on a course already in the tree.

## What each field does

| Field | Replaces | When empty |
|---|---|---|
| `wave_set` | `OceanSurface.wave_set`, which the physics also uses (`Ocean.wave_set`) | the scene's waves |
| `environment` | `WorldEnvironment.environment` (sky, fog, ambient light) | the scene's sky |
| `water_overrides` | adds to `OceanSurface.shader_overrides`, key by key; the scene's other keys stay | the scene's water |
| `lap_levels` | `Course.lap_levels` (the tide) | the scene's tide |

The sun (`DirectionalLight3D`) is not covered, so a night version of a day course would still have a bright sun.

## Decisions and why

- **The overrides sit in their own resource, `CourseConditions`, not as four fields on `CourseInfo`.** A `Weather` resource (issue #23) needs the same fields plus rain and wind, so it can extend `CourseConditions` and reuse `apply_to()`.
- **`Race` applies them before the course enters the tree.** The scene's own `_ready` code then sets everything up once, from the new values: `OceanSurface` hands the waves to `Ocean` and copies the water material with its overrides, and `Course` sets the starting water level from `lap_levels`. This happens before the racers spawn and before anything that reads the course's waves, such as `Course.lap_waves` (see [Wave changes](Wave-Changes)), so a lap with no waves of its own falls back to the overridden waves.
- **Water parameters are added to the scene's, not swapped for them.** Lantern Harbor's darker water sets four parameters; a version that changes only the crests should not lose the other three.
- **Shared files never change.** `OceanSurface` sets its overrides on its own copy of `water/ocean_material.tres`, and the presets and environments are assigned, not edited, so the next race loads them unchanged.
- **Records follow the course id.** `Records` and the ghost files are keyed by `CourseInfo.id`, so a version that shares a scene keeps its own records and ghost with no change to the record code.

## Gull Cove Swell

The example course is Gull Cove on `cove_swell.tres` at 100%, a third higher than Gull Cove's water (troughs to -1.81 m instead of -1.36 m). The issue asked for twice the height, but at 150% the troughs fall below the ramps' foot, 2 m under the rest level, and in the every-course test three of the four computer riders crashed, mostly into the ramps' front edge. At 110% one rider still hit the course rock at 315 m. Higher waves on this layout need a deeper ramp foot (`ramp_bottom` in the spec, as Ebb Reef uses).

`cove_calm.tres` and `harbor_swell.tres` each set `amplitude_scale` twice, and Godot keeps the last value (0.75), so Gull Cove and Lantern Harbor ride the same water, and Gull Cove is not as calm as its conditions line says. This is not changed yet, because fixing it changes how both courses ride.

## Tests

- `test/scenarios/course_conditions.scenario.json` (`test/course_conditions.gd`): 16 checks on real course scenes. Each field is set, empty fields keep the scene's values, water parameters add to Lantern Harbor's own, applying to a course already in the tree works, and the shared material file is unchanged.
- `test/scenarios/course_swell.scenario.json`: a one-lap time trial on Gull Cove Swell. The physics and the drawn water use the swell, and the record and ghost are saved under `gull_cove_swell` while Gull Cove's stay empty.
- `test/scenarios/every_course.scenario.json` races Gull Cove Swell with the other courses: every rider finished, no crashes, at most 1 miss each (seed 1).
