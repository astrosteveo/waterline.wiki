# Weather

Races can have weather: waves, sky, light, fog, water colour, rain and wind, and a change from one weather to another during a race. Added in issues #23 (#62–#65) and #24 (forecasts). It builds on [Course conditions](Course-Conditions) and [Wave changes](Wave-Changes).

## How it works

- **`Weather`** (`weather/weather.gd`) extends `CourseConditions` with changes *relative* to the course, so one weather works on every course, day or night: a storm makes Gull Cove's waves higher and Lantern Harbor's night darker. A field at its default changes nothing. The fields it has from `CourseConditions` replace the course's values, as they do there.
- **`Forecast`** (`weather/forecast.gd`) holds the weather a race starts in and, optionally, the weather it changes into when the leader starts a given lap, and over how long. `Forecast.pick(weathers, seed, laps)` draws one from a seed; `describe()` gives the menus' line ("FOG, THEN STORM ON LAP 2").
- **`RaceWeather`** (`weather/race_weather.gd`): `Race` races in `Game.forecast` or the one `-- --weather` names and adds a `RaceWeather` node, which sets the start weather on copies of the course's environment, sky material and water material before the course enters the tree, then blends every value into the next weather with the waves' own ease (`Ocean.change_waves`), over the same wave time. The announcer calls the change with the weather's `announcement`.
- **Time trials and stunt runs ignore forecasts**, so records and ghosts are always set on the course's own water. Ghost files are unchanged.

| Field | Does |
|---|---|
| `wave_scale` | multiplies the course's wave height (when `wave_set` is empty). Above 1 the waves grow no higher than the course's ramps take (`Course.wave_height_limit()`) |
| `sky_grey`, `sky_brightness` | take colour out of the sky and fog, and dim them |
| `cloud_coverage` | the sky shader's cloud cover (lower covers more); negative keeps the course's |
| `sun_disc`, `sun_energy`, `ambient_energy` | multiply the sun's (or moon's) disc, its light and the ambient light |
| `fog_density`, `fog_sky_affect`, `fog_aerial_perspective` | the fog; negative keeps the course's |
| `water_grey`, `water_brightness` | take colour out of the water and dim it |
| `rain` | 0 (dry) to 1 (a downpour) |
| `wind_direction`, `wind_speed` | the wind (`Ocean.wind`); spray and rain drift with it |
| `order`, `id`, `display_name`, `announcement` | menu order, command-line id, the menus' name, the announcer's line for a change into it |

## The four weathers

In `weather/<id>.weather.tres`:

| Weather | Waves | Look |
|---|---|---|
| Clear | 85% | fewer clouds, light wind |
| Overcast | 115% | grey sky, dimmer sun, light haze, 6 m/s wind |
| Storm | 130% | dark grey sky, no sun disc, rain, 14 m/s wind, darker greyer water, more foam |
| Fog | 80% | fog density 0.02 hiding the sky, grey sky and water |

Within the ramps' limit, the storm's 130% is 130% on Gull Cove and Lantern Harbor, 121% on Ebb Reef, 104% on Whitecap Point and 100% on Gull Cove Swell (whose swell is at the limit already). The limit is the shallowest ramp foot under the lowest tide less 0.2 m: 1.8 m with the usual 2 m foot, because deeper troughs bare the ramp's front edge.

## Forecasts

- **Which weathers a course can have:** `CourseInfo.weathers` (the course tool's `"weathers"`); empty means every weather, as on every course today. `Game.weathers_for(info)`.
- **Championship:** the forecasts for every race are drawn as the cup is chosen (`Championship.draw_forecasts`: `Forecast.pick` from the course's weathers, seeded with `hash([weather_seed, race])`, about half of them changing weather at a lap). The craft select shows race 1's in a panel under the list ("RACE 1: GULL COVE SWELL / FORECAST: FOG, THEN STORM ON LAP 2"), and the standings show the next race's, with CHANGE CRAFT to choose another craft for it. `Game.next_championship_race` sets `Game.forecast`, which the race follows.
- **Quick race:** the course select's WEATHER button (left and right, or a click, which leaves the focus on the list) chooses RANDOM or one of the course's weathers (`Game.quick_weather`). Random draws a forecast, with a chance of a change, as a championship does.
- **Command line:** `-- --weather storm`, or `-- --weather clear,storm --weather-lap 3 --weather-time 30`.

## Rain

`effects/rain.gd` and `rain.gdshader`: 10,000 GPU particles at full strength, falling at 9 m/s plus the wind, emitted 9 m above the camera over 44 × 44 m, ahead of the camera by its own speed and upwind by the drift, so the chase camera stays in the rain at full speed. Each drop is a lit streak along its velocity, at least 1.5 pixels wide (fainter when wider than its 1.5 cm), and fades out over its last 0.5 m above the water (the same Gerstner waves, as an `Ocean` follower), within 2–5 m of the camera and past 14 m. The alpha is clamped: with 4× MSAA an edge pixel is shaded outside the quad, and the negative alpha drew black dashes.

## Decisions and why

- **Relative changes, not absolute values.** A weather scales the course's waves, sky and light instead of replacing them, so four weathers cover every course, by day and by night. Absolute overrides of the sun are in `CourseConditions` (issue #54), for a course variant.
- **The waves only grow to the ramps' limit.** Higher troughs bared the ramps' front edge, and riders hit it head-on.
- **One blend for everything.** The sky, light, fog and water follow the waves' own ease over the same wave time, so the picture and the physics change together and a replay sees the same change.
- **The riders' mistakes have their own random generator.** The rain's `GPUParticles3D` takes a seed from the global generator when it is made; drawn from that generator, the computer riders' mistakes differed with and without rain. `Race._mistake_rng` is seeded first thing in `_ready()`, so the same seed rides the same race in any weather whose waves are the same (on Gull Cove Swell, a storm race is the same race to the millimetre as a calm one).
- **High waves widen the computer riders' berth round rocks** (issue #66; see [Computer riders](Computer-Riders)).

## Cost

Four craft on Gull Cove (RTX 5080, 1920×1080, 600 frames): GPU median 1.04 ms without weather, 1.05 ms in the storm, 1.09 ms during a change from clear to the storm; every weather within 0.04 ms of no weather.

## Tests

- `weather`: the data, `Forecast.pick` and `describe`.
- `race_weather`: a change mid-race, and the time trial's fixed weather.
- `quick_race_weather`: the course select's choice, and that the race follows it.
- `mode_championship`: seed 4's forecasts ("FOG, THEN STORM ON LAP 2", "CLEAR", "CLEAR, THEN OVERCAST ON LAP 2", "STORM, THEN FOG ON LAP 3"), the same again from the same seed.
- `every_course_storm`: every course in the storm, as `every_course` (see [Testing](Testing)).
