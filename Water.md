# Water

How the sea works: one set of wave numbers drives both the drawn water and the physics, so a craft floats exactly on the surface the player sees. See also [Ocean shader](Ocean-Shader) (how the surface is drawn), [Wave changes](Wave-Changes) (changing the waves during a race) and [Weather](Weather).

## How it works

- **One set of numbers.** A `WaveSet` resource (`water/wave_set.gd`) holds up to 16 `GerstnerWave`s (direction, wavelength, amplitude, sharpness, phase, speed). `OceanSurface` packs them into shader uniforms; the `Ocean` autoload uses the same resource for physics queries.
- **The wave formula.** A surface point resting at `p` moves to `p + D * sharpness * A * cos(f)` horizontally and `A * sin(f)` vertically, with `f = k * dot(D, p) - omega * t + phase`, `k = TAU / wavelength`, `omega = sqrt(g * k)`. The GPU copy is `water/gerstner.gdshaderinc`; the CPU copy is `WaveSet.surface_point()` / `sample()`. Keep them in step.
- **Height at a world position.** Because points move sideways, the CPU finds the rest position whose displaced point lies above (x, z) with up to 4 Newton iterations on the 2×2 Jacobian (`WaveSet.find_rest_position`), then evaluates the height and normal there. Measured residual: 0.015 mm worst case over 2000 random points.
- **Cost.** `Ocean.height_at()` takes about 5.4 µs and `Ocean.sample()` (height, normal, water velocity, fold) about 6.7 µs in GDScript with the 8-wave `open_sea` preset. The wave solver is most of the game's script time; its cost grows with the number of waves.
- **Phases are computed on the CPU** in double precision and passed per wave (`wave_phase[]`), so the shader's 32-bit floats never see a large time value.
- **Time.** `Ocean.time` advances once per physics tick, before every other node (`process_physics_priority = -1000`). Rigid bodies read `Ocean.time` in `_integrate_forces` (start of step); nodes placed in `_physics_process` read `Ocean.end_time`; the shader draws at `Ocean.render_time()`, which follows physics interpolation. Never use the shader's `TIME` for waves: it keeps running while the game is paused, including while gdh holds it. Every race starts the wave clock at 0 (`Ocean.reset_time` in `Race._ready`), so a replay or a ghost sees the same water.
- **The mesh.** `OceanSurface` uses a 1024×1024-cell `PlaneMesh` (about 1M vertices). The vertex shader maps it so the middle quarter keeps 0.3 m spacing (±38 m around the camera) and the outer rings spread exponentially to 6 km. The mesh follows the camera in whole 0.3 m steps, so the fine vertices stay on a fixed world lattice and the waves don't shift or shimmer as the camera moves. Waves are faded only where the vertex spacing exceeds 1/8 of their wavelength, which never happens within 38 m of the camera, so the physics and the picture agree wherever a jet ski can be seen up close. Normals are computed per pixel from the same waves, faded where a wave is shorter than a few pixels.
- **Shoreline foam only on scenery.** The shallow-water foam comes from the depth buffer, so on its own it would also coat anything floating just under the surface. `ShoreMap` (one per level) renders the static scenery's heights from straight above once at load (a SubViewport with an orthographic camera and a full-screen pass that turns depth into height, two 8-bit channels, 0.78 m texels over 800 m). The water gives a point under it shoreline foam only if that point lies at most 0.5 m above the highest scenery in the 3×3 texels around it. Rocks and beaches keep their foam; hulls, crates and buoys get none.
- **Underwater shading.** The water's shallow tint applies only where what lies below is the top of the static scenery (the shore map: within 1.5–3 m under its highest point and not above it), so the sides of rocks and posts and hulls under the surface look as deep as the sea around them instead of glowing turquoise. Light reaching underwater objects is dimmed by the water above them (`light_down_scale`).
- **Water level.** `Ocean.level` is set by each course at load (and reset to 0 by every `OceanSurface`, since the autoload outlives scenes). Buoys, wall floats, rings, the chase camera and the physics all read it through `Ocean`; ramps and rocks are fixed, which is what makes them taller at low tide.
- **Wind.** `Ocean.wind` (m/s, horizontal) is the wind over the water; each `OceanSurface` resets it to calm at load and a race's weather sets it. Spray and rain drift with it; the physics doesn't read it.
- **Visual layers.** 1 = static scenery (terrain, rocks, ramps, anything that should get shoreline foam), 2 = moving things (`JetSkiModel` and `Floater` set it on their meshes), 3 = water, 20 = the ShoreMap capture pass, which the game cameras exclude (it also discards itself for any other camera).

## Wave presets

In `water/presets/`:

| Preset | Waves | Used by |
|---|---|---|
| `open_sea` | a 42 m main swell (0.7 m), a 27 m cross swell, a 19 m third swell and five short chop waves down to 3.1 m. Sum of amplitudes 1.66 m, fold 0.38. | the base of Whitecap Point's water |
| `rolling_swell` | a 64 m, 0.9 m swell, a steeper 26 m, 0.55 m swell and little chop | the open-water free ride |
| `cove_calm` | `rolling_swell` at 50% (troughs to −0.91 m) | Gull Cove |
| `cove_swell` | `rolling_swell` at 100% (troughs to −1.81 m) | Gull Cove Swell |
| `harbor_swell` | `rolling_swell` at 55% (troughs to −1.00 m) | Lantern Harbor |
| `whitecap_chop` | `open_sea` with a lower main swell (0.62 m) and stronger chop (0.19, 0.13, 0.07 m) | Whitecap Point |

## Decisions and why

- **PlaneMesh plus a shader mapping instead of a hand-built clipmap.** One continuous grid has no T-junction cracks, Godot builds it in C++ quickly, and the shader knows the spacing everywhere, which the wave fade needs.
- **Newton's method for the inverse.** Fixed-point iteration would shrink the error by only about 0.4 per step with these waves (the fold). Newton's method shrinks it quadratically, so 4 iterations reach 0.015 mm.
- **Steep swells.** `open_sea`'s swells are steeper than real ocean swells so the jet ski can catch air off them. Its fold is 0.38 (the surface can't fold over below 1.0).
- **`rolling_swell` for free ride.** At full speed its steep swell's crests curve down faster than gravity (about 12 m/s² at 17 m/s), so the craft catches air off them head-on but rides smoothly with them or across them. The choppier `open_sea` made it hop off nearly every crest.
- **Foam threshold** (`crest_foam_start` 0.11, `crest_foam_full` 0.42): lower values covered the sea in evenly spaced blobs that made the repeating wave pattern obvious from above.
- **A preset sets `amplitude_scale` once.** Godot keeps the last of two lines setting the same property; until issue #53 `cove_calm.tres` set it twice, so Gull Cove rode at 75% instead of 50%.

## Checks

- **GPU against CPU height.** `res://test/water_match.tscn` draws the water from straight above with `test/ocean_height_debug.gdshader`, which encodes the drawn height in the red and green channels. `scene.check()` reads the frame back and compares 14,400 pixels with `Ocean.height_at_time()`. At three wave times: mean error 0.63 mm, RMS 0.80 mm, worst 3.4 mm (at the edge of the fine region, where the shortest waves start to fade). The `water_match` scenario runs it; by hand: `gdh live start --project godot --session wm --scene res://test/water_match.tscn`, `gdh live step 30 --session wm`, `gdh live eval "scene.check()" --session wm`.
- **By eye.** Five `WaterProbe` poles in `levels/water_test.tscn` are placed every physics tick at the CPU height; each turns from yellow to magenta exactly at that height, with black rings every 5 cm. The water meets every pole at the colour change (`docs/screenshots/m1_probe_waterline.png`).
- **Frame time.** `gdh live bench 600` on an RTX 5080 at 1920×1080, the water alone: GPU median 0.61 ms, p99 0.86 ms.

## Rough edges

- The eight waves repeat visibly when seen from high above; at riding height it isn't noticeable.
