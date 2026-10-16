# Wave changes

A race can change its waves from one `WaveSet` preset to another over a given time, for example a swell that builds on the last lap. The physics and the drawn water match through the whole change. Added in issue #22.

## How to use it

- **From a course:** set `Course.lap_waves` (Inspector group "Waves") to one `WaveSet` per lap, from the first. An empty entry keeps the waves of the lap before it, and empty entries all the way back mean the course's own waves (its `OceanSurface`'s). When the leader starts a lap whose waves differ, `Race` starts the change and emits `waves_changed(waves)`. `Course.wave_change_time` (default 20 s) sets how long it takes. This works like `Course.lap_levels` for the tide.
- **From code:** `Ocean.change_waves(target, seconds)`. [Weather](Weather) calls it (through `RaceWeather`) to change the weather during a race. Calling it again during a change starts the new change from the waves as they are at that moment.
- **Lower level:** `WaveSet.changing_to(target, start_time, duration)` returns a new `WaveSet` that changes over wave time. `is_changing()`, `change_end()`, `change_weight(t)` and `finish_change()` describe and end it.

## Decisions and why

- **Only amplitudes change.** A wave's phase is `k * dot(D, p) - omega * t + phase`, with `k` and `omega` set by the wavelength. Changing a wavelength during a race would make the surface jump, so each wave keeps its wavelength, direction, phase, sharpness and speed. The first preset's waves fade out and the second's fade in.
- **Shared waves change in place.** When both presets have a wave with the same direction, wavelength, sharpness, phase and speed, it becomes one wave whose amplitude moves from one value to the other. The presets in `water/presets/` are mostly the same waves at different heights, so Gull Cove's waves changing to `rolling_swell` use 7 waves, not 14. Different waves add up: `open_sea` (8) to `rolling_swell` (7) uses 15. Above 16 (`WaveSet.MAX_WAVES`) the change warns and leaves out the waves past 16.
- **A copy, never the preset.** `changing_to` builds new `GerstnerWave`s, so the preset file, which the course scene shares with every later race, never changes. The next race loads the course's own waves again.
- **A function of wave time.** The amplitude at time `t` is `lerp(start, end, smoothstep((t - start_time) / duration))`, so the waves start and stop changing gently. It depends on nothing but `t`, and `Race` resets the wave clock to 0 at the start, so a replay with the same seed sees the same water. A change starts at `Ocean.end_time` of the tick that asks for it, so anything that already read the water in that tick read the same heights the new set gives.
- **The shader gets the amplitudes for the time it draws.** The CPU computes each wave's amplitude at `Ocean.render_time()` and sends the `wave_shape` uniform every frame while a change runs, to the `OceanSurface` and to every `Ocean.add_follower` material. The shader is the same as for fixed waves. During a change from `open_sea` to `rolling_swell`, `test/water_match.tscn` measured a mean error of 0.38 to 0.55 mm and at most 2.9 mm, the same as on fixed waves (0.63 mm, 3.4 mm).
- **Faded waves are dropped at the end.** Once `Ocean.time` passes the end, `Ocean` calls `finish_change()`, which drops the waves that faded to zero, so they cost nothing afterwards. No query after that time sees a different height.
- **The drawn water follows the Ocean autoload.** In the game, `OceanSurface` takes any set that replaces `Ocean.wave_set`, so code changes the waves through `Ocean` alone.
- **Water velocity** in `WaveSet.sample()` leaves out how fast the amplitudes change. It is tiny next to the waves' own motion.

## Cost

With four computer riders on Gull Cove (`--watch`, profiler on), the game's processing and physics took 2.06 ms a frame (median) on 7 waves, and 2.42 to 2.46 ms during a change to `open_sea` (15 waves). The physics part grew from 0.88 to 1.21 ms, most of it the wave solver, whose cost grows with the number of waves. A change between presets that share their waves costs nothing extra.

## Tests

- `test/scenarios/water_change.scenario.json`: the CPU checks in `test/wave_change_check.gd` (the change starts and ends exactly at the two presets, moves smoothly, repeats exactly, merges shared waves, warns past 16 waves and leaves the presets as they were), and the drawn water against the CPU heights before, during and after a change.
- `test/scenarios/race_waves.scenario.json`: `Course.lap_waves` on Gull Cove changes the waves when lap 2 starts, the drawn water follows, the change ends after `wave_change_time`, and the next race starts on the course's own waves.
