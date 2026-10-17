# Effects and sound

The wake, spray, sound, music, announcer, and the options. See also [Water](Water) and [Weather](Weather) (rain).

## Wake

`effects/wake.gd`, `wake.gdshader`: every 0.7 m on the water at over 2 m/s the craft drops a point at its stern, stored as the *rest* position of the surface under it (`WaveSet.find_rest_position`, once per point). The shader includes `gerstner.gdshaderinc` and is an `Ocean` follower, so every vertex rides the same waves the water draws, on the GPU, with no height queries per frame. Three ribbons are rebuilt each frame from the points' ages: a churned trail behind the stern (1 m wide, growing 0.9 m/s, gone in 2.2 s) and two arms spreading at 32% of the speed they were made at (a V), fading over 4 s. Foam strength follows the speed and doubles while carving; a noise texture breaks it into patches as it fades. The material has `render_priority` 1 so it draws after the water (both are in the transparent pass, and the water's huge bounds would otherwise sort it last).

## Spray

`effects/spray.gd`, `spray.gdshader`: GPU particles in world space: a rooster tail from the jet while the intake bites, bow spray growing with the square of the speed, a sheet off the outside of a carve or slide (the side the craft slides toward), and a burst at each judged landing and each crash. The wind (`Ocean.wind`) pushes it at 0.8 m/s² per m/s of wind. Each emitter's particles leave with a share of the craft's velocity (`inherit_velocity_ratio`): what they lose, they fall behind by. The rooster tail keeps 0.7, the bow spray 0.4 (living 0.45 s), the carve sheet 0.5 and the landing splash 0.5, so each trails back from where it is thrown in a continuous sheet. A share near 1 keeps the spray in a cloud round the craft; near 0 a fast craft leaves it where it was thrown, in a line of puffs a frame's travel apart. The shader reads the wave height under each particle from the same Gerstner waves and fades the particle out over its last 0.35 m above the water, so nothing reaches the surface to be cut flat.

Lessons, each seen in screenshots:

- `billboard_keep_scale` must be on, or every particle draws a full meter across.
- Particles must update every frame (`fixed_fps = 0`) and spawn over a small box, or a fast craft leaves them in rows.
- A `GPUParticles3D` doesn't hand its velocity to its particles: it works it out twice a frame from one previous position, after the physics tick and again in process, where it has moved no further, so the renderer gets zero. `Spray` gives each emitter the craft's velocity itself (`RenderingServer.particles_set_emitter_velocity`), after the emitters' own processing (`process_priority` 1). Without it every share is in effect 0: the spray stays where it was thrown, and at full speed the bow spray draws as a string of separate puffs.
- Spawn points sit above the waterline, because the water writes depth and cuts any particle below it with a hard straight edge.
- A backlit, lit material keeps spray bright against the sun and dark at night.
- Spray fades out within 3–6 m of the camera, so the chase camera never looks through a cloud.

The spray is soft round puffs, a stylised look.

![The bow spray at full speed before issue #75 (top: a string of puffs from the side, thin trails from behind) and after (bottom)](https://raw.githubusercontent.com/astrosteveo/waterline/main/docs/screenshots/bow_spray.png)

## Sound

Every sound is made by kiln from the recipes in `art/audio/`, in Python with kiln's synthesis kit (see [kiln's README](https://github.com/astrosteveo/waterline/blob/main/pipeline/README.md#a-sound-recipe)), and written as WAV files to `assets/audio/`; nothing is recorded or taken from a sound library. `SoundBank` names the sounds the game plays besides the engines; each craft's `EngineVoice` (`audio/engines/<craft>.tres`) holds its engine's. Look at a recipe's preview sheet in `build/kiln/audio/.../preview.png` (waveform, spectrogram, loop seam), and at a `gdh movie`'s `audio.png` for how it plays in the game; then listen.

### Engines

Each craft has an engine of its own, to suit how it rides:

| Craft | Engine | Idle, full throttle, limiter (rpm) |
|---|---|---|
| Skipjack | two-stroke twin: raspy, quick to rev, stuttering off the throttle | 1400, 7000, 7300 |
| Petrel | two-stroke triple: a smoother, higher buzz | 1350, 7100, 7400 |
| Tradewind | four-stroke triple: even, with a growl at the top | 1750, 7800, 8100 |
| Swordfish | four-stroke four: deep and heavy, slow to wind up | 1600, 7300, 7600 |

The engine model (`art/audio/engines/_engine.py`) builds each firing as an exact click shaped into a pressure pulse and coloured by the exhaust's resonances. A two-stroke fires every cylinder each turn and a four-stroke every other turn, so Skipjack at 7000 rpm fires 233 times a second and Tradewind at 8000 rpm 200. The cylinders burn a little differently, which gives the lope at the engine's cycle rate, and each firing varies, more at low revs and light load. Under the firings run a burst of noise with each (the rasp of a two-stroke's port), the intake breathing, the water-cooled exhaust gurgling at the waterline at low revs, mechanical patter, and the jet pump's whine at its blade rate (the pump is on the crankshaft: 3 blades at 8000 rpm whine at 400 Hz). Kiln makes 1.2 s loops at five revs from idle to the limiter, with the throttle open (`<craft>_on_<rpm>`) and shut (`<craft>_off_<rpm>`: weak firings, a two-stroke missing some), and the starter cranking the engine over until it catches (`starts_<craft>`).

`EngineSound` (on each craft) works out the revs (`rpm`) the way a jet ski's go:

- The throttle sets them, more than the speed: idle + (full − idle) × √thrust, since the pump's thrust grows with the square of its revs, and 3% higher at top speed, where the water rammed into the intake eases the pump. They head there with the voice's spool times, slower up under load than with the pump out of the water, and faster down (the loaded pump brakes the engine). From a standstill Tradewind reaches 7630 rpm in a second at full throttle; let go at 54 km/h, its revs fall to idle in about 1.5 s while the craft coasts on to 28 km/h.
- With the intake out of the water (`JetSki.intake_wet`) the pump has nothing to push and 40% throttle takes the engine to its limiter, which cuts the ignition for 45 ms each time the revs reach it: in the air at full throttle the engine bounces off it.
- The lanyard: when the rider comes off the craft (the physics already cuts the thrust) the engine stops and its revs die within half a second. As the rider climbs back on the starter cranks it over; it catches 0.55 s in (`EngineVoice.start_catch`, `CATCH` in the recipe), its revs flaring to 1.5 times idle.

The two loops either side of the revs play, crossfaded at equal power on a log scale of revs and bent in pitch to them (by at most about a fifth), the throttle-open and throttle-shut recordings crossfaded by the load (the thrust, 0 while the limiter cuts). Loops that can't be heard are paused. `EngineVoice.problems()` checks a voice's loops are at the revs it lists and loop.

### Water

Most of what water sounds like is air bubbles ringing (`art/audio/water/_water.py`): a bubble of radius r rings at about 3.26 / r Hz (1 mm at 3.3 kHz, 10 mm at 330 Hz), dies away faster the smaller it is, and rises in pitch as it does; there are many more small bubbles than large. Splashes, the wake's fizz and water lapping at the hull are crowds of them over the broadband noise of spray.

- **Loops**, set by the speed, how much of the hull is wet and the thrust: `hull_wash` (lapping and gurgling, a little even at a standstill, gone by 10 m/s), `hull_rush` (spray hissing off the hull, small bubbles fizzing, the hull chattering over ripples; from 3 m/s, full by 16) and `hull_jet` (the jet's water roaring out of the nozzle, bent in pitch with the revs, silent with the intake out of the water).
- **Splashes:** three each of `hop`, `land` and `crash`, and four hull `slaps`. A slap plays when a hull point meets the water faster than 1.5 m/s (`JetSki.slam_speed`), at most every 0.14 s, louder up to 5 m/s; coming down after a hop of 0.12–0.3 s, a small splash instead. A jump long enough to be judged splashes through `landed`, a crash through `crashed`. On open water at full throttle in a turn the hull slams down faster than 2.2 m/s about every 3 s.

### Race

`RaceSounds` plays the start clock's beep at each count, the starter's air horn at the start (two horns a major third apart, as a dual-tone horn has), a buoy's bronze bell for a buoy passed on its marked side (a bell's partials aren't harmonic: hum, prime, minor third, fifth, octave and higher, each dying at its own rate), a dull clank and a buzz for a miss, a struck-bar chime for a stunt ring, and a brass fanfare at the finish.

### Buses

Master (with a hard limiter at −1.5 dB), Engine (the engines, starters and jets), Effects (the water, splashes and race sounds), Music, and Voice (the announcer), which ducks Engine and Music while he speaks. Four craft at full throttle within 3–8 m of the camera at the start peak at −0.6 dB on the Engine bus and −4.3 dB on Master; a 30 s recording of a four-craft race peaks at −3.4 dB.

## Music

Three tracks, written as code in `art/audio/music/` and played by a band of instruments made with kiln's kit (`_band.py`: drums from sines and noise, a plucked synth bass and a slapped one, an FM electric piano, a pad, a steel pan and a marimba from struck modes, a synth lead, brass, an arpeggio pluck). A song is written down as lines of notes over bars (`C5 - E5 . G5`, a step a token), drum patterns (`x...x...`), chord progressions in lead-sheet names (`Fmaj7 | Em7 A7`, voiced close and led smoothly) and bass patterns from the chords; `Song.render` mixes the parts to stereo with a reverb, an echo, ducking under the kick for the parts that pump, and a compressor, and the whole loops (notes and tails past the end come in at the start). Kiln writes them as Ogg Vorbis; each `.ogg.import` has `loop=true`.

| Track | Where | Feel |
|---|---|---|
| Slack Tide | the menus | 104 bpm, F major: steel pan over an electric piano chopping the offbeats, soft hand drums; 24 bars, 55 s |
| Open Throttle | races | 136 bpm, A minor: a galloping bass pumping with the kick, arpeggios, synth lead and brass stabs; 40 bars, 71 s |
| Reef Runner | races | 118 bpm, B minor funk: slapped bass, electric piano stabs, steel pan, congas, a lead for the chorus; 32 bars, 65 s |

`Music` (autoload) plays one track at a time on the Music bus, fading the last out as the next comes in: Slack Tide in every scene but a race; in a race nothing through the countdown, then the course's track with the starting horn. The courses take the race tracks in turn, in the order `Game.courses` lists them. While the game is paused the music dips 8 dB and plays on. In the game the loop has no gap or click: across Slack Tide's join a recording holds its level and its biggest step is no bigger than elsewhere.

## Announcer

`race/announcer.gd`: lines across the top of the screen and a voice on the Voice bus, one at a time for 2.4 s (or while the voice speaks, if longer), dropped if they waited 3 s, important ones cutting in and cutting off the voice, so the announcer never talks over himself. It calls the start, lead changes (at most every 5 s), the player moving up, the final lap, crashes, stunts, full power, disqualifications, the winner, photo finishes (under 0.3 s apart), the tide, a weather change, and in the solo modes ring chains, lap records and the last ten seconds. `Announcer.history` keeps every line shown and `voiced` each one's id, for tests.

Each kind of call is a template in `Announcer.CALLS` with {rider}, {course}, {stunt}, {place}, {rings} or {time} in it; the screen shows it in capitals with the rider's name coloured, the voice says it with places as words ("second"). Every line is recorded whole, a clip for each rider, course and stunt it names, so the voice keeps its delivery: `Announcer.every_line` lists all 164 (four riders, seven course names, four stunts, four weathers), each with an id that names its clip, `assets/audio/voice/<id>.ogg` (`wins_koa_gull_cove`, `moves_up_marina_second`, `rings_5`). A solo finish's voice leaves out the time the screen shows, and ring chains past 15 only show.

`tools/voice/voice_tool.py` records them with VoiceStudio, running locally: it asks the game for the lines (`test/tools/announcer_lines.tscn`), records each new or changed one in the VoiceStudio profile "Waterline Announcer" (made from its "Hype Host" voice, with a fixed seed; an original designed voice, not a clone of anyone's), trims the silence round it, fades its ends and brings every clip to one loudness (−17 dB RMS over the speech, peaks under −1 dB), and writes Ogg. `tools/voice/voice.lock.json` records the words and settings of each clip. `--check` has VoiceStudio's speech recognition hear every clip back and lists the ones that don't say their line: all 164 match (it hears "Ines" as "Ennis").

While the announcer speaks, compressors keyed to the Voice bus duck the music (by about 10 dB) and the engines (about 4 dB), so he's heard over four craft.

## Options

`Settings` (autoload) applies and saves master, engine, effects, music and voice volumes (linear 0–1 on the buses), fullscreen, and every rebindable action's events (`user://settings.cfg`). `OptionsPanel` works over the main menu and over the pause menu: sliders, a FULLSCREEN: ON/OFF button, a keyboard and a gamepad button per action (press it, then the new key or button; Escape cancels; a binding taken by another action swaps), RESET CONTROLS, CLEAR RECORDS (press twice). Closing OPTIONS returns the focus to it.

The menus share one look (`MenuStyle`); its font sits in a static variable, which `Game._exit_tree` releases so nothing is reported leaked at exit.

## Tests

`announcer_voice`: the call to the start line says its clip, the start cuts it off with its own, every line the game can call has a clip, the voice ducks the music and engines. `music`: Slack Tide in the menus on the Music bus at 60%; a race silent through the countdown, its course's track with the horn; the courses taking the tracks in turn; every track looping; Slack Tide again back in the menus. `engine_sound`: idling at a standstill; full throttle near full revs within 1.5 s; let go, back near idle while the craft coasts on; in the air up to the limiter, which cuts; a landing splashes; thrown off, the engine stops; climbing on, the starter cranks and it catches; every voice's loops at their revs. `spray_trails`: at full speed the rooster tail's particles reach less than 8.5 m behind the nozzle and the bow spray's less than 7.5 m (11.2 and 8.2 m when they kept none of the craft's velocity). `menu_options` (volume sliders and buses, rebinding, swapping a taken key, focus back on OPTIONS, settings saved and loaded, the pause menu).
