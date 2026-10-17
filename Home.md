# Waterline

A jet ski racer in Godot 4.7 (Forward+, typed GDScript, Jolt physics). A 1996 jet ski racer inspired it, but it aims for a sim feel, with craft that handle like real jet skis. All names, art, sound and courses are original. How to run it and the controls are in the [README](https://github.com/astrosteveo/waterline#readme). What's planned or broken is in the [issues](https://github.com/astrosteveo/waterline/issues).

These pages explain how the game works and why. Each page covers one part of the game; update a page in the same change that alters what it describes.

## Pages

**The water and the craft**
- [Water](Water): the waves, how the physics and the drawn water agree, the presets.
- [Ocean shader](Ocean-Shader): how the sea surface is drawn, such as refraction.
- [Wave changes](Wave-Changes): changing the waves during a race.
- [Jet ski](Jet-Ski): the craft's physics, the chase camera, the tuning numbers.
- [Crashes and stunts](Crashes-and-Stunts): crashes, remounting, stunts and landings.
- [Craft and hull scenes](Craft-and-Hull-Scenes): craft of another shape, and real hull models.
- [Riders and craft](Riders-and-Craft): the riders, the craft, their stats, the select screens.

**Courses and races**
- [Courses](Courses): how a course works, and the courses that ship.
- [Course tool](Course-Tool): laying out a course from a spec, reversed and mirrored versions.
- [Scenery](Scenery): the kiln-built models and textures courses are drawn in, and the palm trees.
- [Course conditions](Course-Conditions): racing a course in other waves, sky, water, tide or sun.
- [Weather](Weather): weathers, forecasts, rain and wind.
- [Races](Races): the race, the rules, the HUD, the results, the command line.
- [Computer riders](Computer-Riders): the racing line, steering, traffic, skill and mistakes.
- [Game modes](Game-Modes): the menus, championship, time trial, stunt mode, ghosts and records.
- [Effects and sound](Effects-and-Sound): wake, spray, the engines and the other sounds, the announcer, options.

**Working on it**
- [Testing](Testing): CI, the gdh scenarios, the every-course test, builds, and what the checks can't see.

## Where things are

The Godot project is in `godot/` (where `res://` points); `art/` holds the recipes kiln builds the models, textures and sounds from, `pipeline/` kiln itself, `tools/` the course tool and its specs and the voice tool that records the announcer, and `docs/` the screenshots. Inside `godot/`:

```
water/          WaveSet + GerstnerWave, the Ocean autoload, OceanSurface, the water shader,
                Floater, ShoreMap; presets/ (the wave presets)
environment/    sky shader, day and night environments, Sun, Terrain and its shader, Rock, Pier,
                LampPost, HarborBuilding, SceneryModel; materials/ (terrain, rock, wood)
assets/         what kiln builds from art/: models/ (craft, riders, course, harbor, rocks,
                plants, props), textures/ and audio/ (engines, water, race, music)
jetski/         JetSki, JetSkiTuning, RiderControls, PlayerInput; tuning/default.tres;
                model/ (JetSkiModel and the hull paint shaders)
cameras/        ChaseCamera, FreeCamera, CameraSwitcher
course/         Course, CourseGate, CourseProgress, CourseInfo, CourseConditions, Buoy, Ramp,
                StartGate, StuntRing
craft/          CraftProfile, the four craft (.tres), example craft scenes, hulls/
riders/         RiderProfile and the four riders (.tres); their bodies are in assets/models/riders/
race/           Race (race.tscn), RaceRules, RacerState, AIDriver, RacingLine, TimeTrial,
                StuntMode, ghosts, HUD, results, Announcer, PauseMenu
weather/        Weather, Forecast, RaceWeather and the weathers (<id>.weather.tres)
game/           the Game autoload (scene flow), Championship, CupInfo, Records, Settings
cups/           the championship cups (<id>.cup.tres)
menus/          the menus (main_menu.tscn is the main scene), MenuStyle, OptionsPanel
effects/        Wake, Spray, EngineSound, Rain
audio/          SoundBank (the sounds by name), EngineVoice and each craft's engine (engines/),
                the Music autoload
levels/         the courses (<id>.tscn, <id>.course.tres, <id>_map.png, written by the
                course tool), open_water.tscn (free ride), water_test.tscn
props/          crate.tscn
debug/          WaterProbe, DebugHud (F3), RideRecorder, DemoDriver
test/           check_project.sh (CI), scenarios/, every_course.tscn, water_match.tscn,
                tools/ (autodrive.py, rider_bench.py, announcer_lines.tscn), craft/, fixtures/
physics_layers.gd  the physics layer bits (PhysicsLayers.SCENERY and so on)
```
