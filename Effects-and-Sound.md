# Effects and sound

The wake, spray, sound, announcer, and the options. See also [Water](Water) and [Weather](Weather) (rain).

## Wake

`effects/wake.gd`, `wake.gdshader`: every 0.7 m on the water at over 2 m/s the craft drops a point at its stern, stored as the *rest* position of the surface under it (`WaveSet.find_rest_position`, once per point). The shader includes `gerstner.gdshaderinc` and is an `Ocean` follower, so every vertex rides the same waves the water draws, on the GPU, with no height queries per frame. Three ribbons are rebuilt each frame from the points' ages: a churned trail behind the stern (1 m wide, growing 0.9 m/s, gone in 2.2 s) and two arms spreading at 32% of the speed they were made at (a V), fading over 4 s. Foam strength follows the speed and doubles while carving; a noise texture breaks it into patches as it fades. The material has `render_priority` 1 so it draws after the water (both are in the transparent pass, and the water's huge bounds would otherwise sort it last).

## Spray

`effects/spray.gd`, `spray.gdshader`: GPU particles in world space: a rooster tail from the jet while the intake bites, bow spray growing with the square of the speed, a sheet off the outside of a carve or slide (the side the craft slides toward), and a burst at each judged landing and each crash. The wind (`Ocean.wind`) pushes it at 0.8 m/s² per m/s of wind. Each emitter's particles leave with a share of the craft's velocity (`inherit_velocity_ratio`): what they lose, they fall behind by. The rooster tail keeps 0.7, the bow spray 0.4 (living 0.45 s), the carve sheet 0.5 and the landing splash 0.5, so each trails back from where it is thrown in a continuous sheet. A share near 1 keeps the spray in a cloud round the craft; near 0 a fast craft leaves it where it was thrown, in a line of puffs a frame's travel apart. The shader reads the wave height under each particle from the same Gerstner waves and fades the particle out over its last 0.35 m above the water, so nothing reaches the surface to be cut flat.

Lessons, each seen in screenshots:

- `billboard_keep_scale` must be on, or every particle draws a full meter across.
- Particles must update every frame (`fixed_fps = 0`) and spawn over a small box, or a fast craft leaves them in rows.
- A `GPUParticles3D` doesn't hand its velocity to its particles: it works it out twice a frame from one previous position, after the physics tick and again in process, where it has moved no further, so the renderer gets zero. `Spray` gives each emitter the craft's velocity itself (`RenderingServer.particles_set_emitter_velocity`), after the emitters' own processing (`process_priority` 1). Until issue #75 every share was in effect 0, so all the spray stayed where it was thrown: at full speed the bow spray drew as a string of separate puffs.
- Spawn points sit above the waterline, because the water writes depth and cuts any particle below it with a hard straight edge.
- A backlit, lit material keeps spray bright against the sun and dark at night.
- Spray fades out within 3–6 m of the camera, so the chase camera never looks through a cloud.

The spray is soft round puffs, a stylised look.

![The bow spray at full speed before issue #75 (top: a string of puffs from the side, thin trails from behind) and after (bottom)](https://raw.githubusercontent.com/astrosteveo/waterline/main/docs/screenshots/bow_spray.png)

## Sound

`audio/sound_bank.gd`: every sound is generated in code at 22,050 Hz the first time it is used, no files; `SoundBank` is the one place sounds come from (issue #78 is replacing them with recordings).

- **Engine:** an 80 Hz stack of harmonics pulsing at 40 Hz over rough noise, a 0.5 s seamless loop. `EngineSound` (on each craft, 3D) sets its pitch from 0.55 at a standstill to 1.55 at the craft's top speed, plus 0.18 with the throttle and up to 0.35 more while the jet is out of the water, and its volume from −20 to −9 dB with throttle and speed.
- **Water:** a hiss (band-limited noise) follows the speed while the hull is wet; a splash plays at each landing and crash.
- **Race:** `RaceSounds` plays countdown beeps, a bell or buzz at each buoy, a ring chime and a finish fanfare.
- **Buses:** Master (with a hard limiter at −0.5 dB), Engine, Effects. No music yet (issue #79). Before the limiter and a quieter, darker hiss, four craft at speed clipped 5707 samples in 9 s; after, a 30 s four-craft recording peaks at −0.46 dBFS.

## Announcer

`race/announcer.gd`: lines across the top of the screen, one at a time for 2.4 s, dropped if they waited 3 s, important ones cutting in. It calls the start, lead changes (at most every 5 s), the player moving up, the final lap, crashes, stunts, full power, disqualifications, the winner, photo finishes (under 0.3 s apart), the tide, a weather change, and in the solo modes ring chains, lap records and the last ten seconds. `Announcer.history` keeps every line for tests.

## Options

`Settings` (autoload) applies and saves master, engine and effects volumes (linear 0–1 on the buses), fullscreen, and every rebindable action's events (`user://settings.cfg`). `OptionsPanel` works over the main menu and over the pause menu: sliders, a FULLSCREEN: ON/OFF button, a keyboard and a gamepad button per action (press it, then the new key or button; Escape cancels; a binding taken by another action swaps), RESET CONTROLS, CLEAR RECORDS (press twice). Closing OPTIONS returns the focus to it.

The menus share one look (`MenuStyle`); its font sits in a static variable, which `Game._exit_tree` releases so nothing is reported leaked at exit.

## Tests

`spray_trails`: at full speed the rooster tail's particles reach less than 8.5 m behind the nozzle and the bow spray's less than 7.5 m (11.2 and 8.2 m when they kept none of the craft's velocity). `menu_options` (volume sliders and buses, rebinding, swapping a taken key, focus back on OPTIONS, settings saved and loaded, the pause menu).
