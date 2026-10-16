# Testing

What checks the game, how to run each check, and what they can't see.

## CI

GitHub Actions runs `.github/workflows/check.yml` on every pull request and every push to main, on a GitHub-hosted Ubuntu runner. It downloads the official Godot Linux build (checked against the release's SHA-512 sum and cached between runs), then runs `godot/test/check_project.sh`, which:

1. Imports the project headless from a clean checkout (`godot --headless --import`).
2. Runs `test/check_project.gd`, which loads every script, scene and resource, skipping hidden folders and folders with a `.gdignore` file. Loading compiles each script, and each scene and resource loads the files it refers to. Nothing is added to the scene tree, so no game code runs apart from the autoloads.

The check fails if Godot exits with a non-zero code or prints an error line (`ERROR:`, `SCRIPT ERROR:`, `SHADER ERROR:`) in either step. It reads the output because Godot's import exits with 0 even when a file fails to import. So it catches script parse and type errors, files that fail to import, and scenes or resources that refer to a missing file. It does not run the game, so it misses errors that only happen while playing. Warnings show on the run page but don't fail the check; each error shows as an annotation, at the script line when Godot names one.

Run the same check locally with `godot/test/check_project.sh` (set `GODOT` to use a binary other than `godot` on the PATH). To move to a new Godot release, change `GODOT_VERSION` and `GODOT_SHA512` in the workflow; the sum is in the release's `SHA512-SUMS.txt`.

## Scenarios

The gdh scenarios in `godot/test/scenarios/` replay input frame by frame and check the running game. They are not part of CI, because they render on a real GPU and GitHub-hosted runners have none. Run them locally before merging a change to gameplay, rendering or the menus:

```sh
gdh test --project godot                                         # all of them
gdh scenario run --project godot godot/test/scenarios/race_crash.scenario.json
```

They check ranges, not exact values, so small tuning changes don't break them. Each wiki page lists the scenarios for its part of the game.

## Every course

`test/scenarios/every_course.scenario.json` starts `test/every_course.tscn`, which races four computer riders over every course in `Game.courses`, all laps, on seed 1, one course after another. A course added to `Game.courses` is raced with no change to the test. The scenario fails if a rider doesn't finish within 150 s of race time per lap, crashes, is disqualified or misses more than 3 buoys, and on any engine error or warning. It prints each course's lap times, misses, crashes and ramps taken per rider as `game:` lines on stderr: a ramp counts as taken when a rider still aboard passes its middle within its width, and each one passed beside is printed with how far from the middle (`ramp:` lines). That isn't a failure: a rider makes way for another craft. `every_course_storm` races the same courses in the storm (`-- --weather storm`).

To race other seeds or some courses: `gdh live start --project godot --session ec --scene res://test/every_course.tscn --seed 2 -- --courses gull_cove,ebb_reef`. A full run takes about 3 minutes per seed.

Over seeds 1–3 (84 rider races each): no crashes, 30 misses in calm water and 42 in the storm (44 and 45 before the ramp rule of issue #88).

## Other tools

- `test/water_match.tscn`: the drawn water against the CPU heights (see [Water](Water#checks)).
- `test/wave_bench.gd`: the wave solver's cost.
- `test/tools/autodrive.py`: a test driver that rides the player's craft through gdh with real input (gamepad stick, or `--keyboard`): every few frames it reads the craft's position and steers toward a point ahead on a line through each buoy's passing side. `--laps`, `--shots OFFSETS`, `--start-offset/--start-lateral/--start-speed`, `--lateral` and `--wrong-side INDEX` set up tests; `--out` saves a log of position, speed, airborne and lateral. It knows nothing of rocks; the computer riders' `RacingLine` does.
- `test/tools/rider_bench.py --flat`: acceleration, top speed and U-turns per rider (see [Riders and craft](Riders-and-Craft)).
- `test/fixtures/`: saved `user://` folders for scenarios (hidden from Godot).
- `-- --watch` on the race scene, or `Race.autopilot()`, lets the computer ride any racer.

## Builds

Only the `.mono` export templates are installed, so exports run with `godot-mono`:

```sh
GODOT=/usr/bin/godot-mono gdh export --project godot --preset Linux --smoke 10
GODOT=/usr/bin/godot-mono gdh export --project godot --preset Windows
```

They write `build/linux/waterline.x86_64` and `build/windows/waterline.exe`, with the game data packed inside; `test/` and `captures/` are left out.

## What the checks can't see

- A replay of a gdh session reaches the same state, but screenshots differ in about 0.5% of pixels around the rider (the pose eases in `_process`), so screenshot baselines need a tolerance.
- Pausing uses `SceneTree.paused`, which gdh also uses to hold the game, so a gdh step runs a paused game: scenarios can check the pause menu opens and closes, not that the race stops. Check that by hand in a real-time run (`gdh live run`).
- The headless editor (gdh's bridge) writes `shader_parameter/x = null` lines into materials when it resaves them, and once dropped the water material's textures when a global shader uniform was missing. Prefer writing `.tres`/`.tscn` files by hand and leave the bridge stopped unless needed.
- `RenderingServer.global_shader_parameter_get` fails outside the editor, so tests read global shader parameters some other way.
