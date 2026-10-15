# Game modes

The scene flow between menus and races, the four modes, ghosts and records. See also [Races](Races) and [Weather](Weather) (forecasts).

## Scene flow

`Game` (`game/game.gd`, an autoload) holds the riders, craft, courses (`CourseInfo`), cups (`CupInfo`) and weathers, the player's choices, the mode, the championship under way and the records, and changes scenes:

main menu → (in a championship, cup select →) rider select → craft select → course select (or the championship's next course) → race → results → back.

Each screen calls `Game` (`start_mode`, `cup_chosen`, `rider_chosen`, `craft_chosen`, `course_chosen`, `goto_standings`, `change_craft`, `next_championship_race`, `goto_main_menu`...), so screens don't know about each other. ui_cancel goes back a screen. `Race` reads `Game.mode` and sets itself up; `-- --mode NAME` sets the mode from the command line for tests. The main menu refocuses the mode last chosen.

## Modes

- **Quick race:** one race against the other three riders. The course select's WEATHER button chooses random or one of the course's weathers.
- **Championship** (`Championship`): the player first picks a cup on the cup select screen (`menus/cup_select.tscn`: each cup's courses, laps and rivals). A cup (`CupInfo`, one `*.cup.tres` in `res://cups/`, found by `Game.find_cups()` and sorted by `order`) holds a name, its courses in race order, the laps per race (0: each course's own) and a skill offset added to each computer rider's skill in its races (kept within 0 to 1; `Race.skill_offset`).
  - The **Coast Cup** is the four layouts at 3 laps. The **Pro Cup** races Gull Cove Swell in place of Gull Cove, then the other three, with the computer riders 0.1 sharper (Koa 1.0, Ines 0.9, Dax 0.8).
  - Each course of the cup in turn, points 10/6/3/1 by place (none when disqualified). After each race the standings (`menus/standings.tscn`) show this race's points and the totals, then the next course and its forecast, with NEXT RACE, CHANGE CRAFT and QUIT. The champion comes after the last race; equal points go to the better place in the last race. CONTINUE on the results records the order as it stands (riders still out are placed where they are).
  - The original needed a points total to go on; this one always runs every race of the cup, so a bad race isn't the end.
- **Time trial** (`TimeTrial`): alone from the middle of the grid, 3 laps, on the course's own water (forecasts don't apply). The HUD shows the record and the best lap, and each lap call adds the difference from the record run at the same point (green ahead, red behind). At the finish `Records` keeps the race time and best lap if they are better (with the rider and the craft), and a race record saves the run as the course's ghost.
- **Stunt mode** (`StuntMode`): one lap against a clock of 0.1 s per meter of the lap, rounded up to 5 s (Gull Cove 65 s). Rings (`StuntRing`) float along the racing line every 50 m, clear of buoys and ramps by 18 m, and an air ring hangs 9 m past each ramp's lip, 1.2 m above it, where a full-speed jump flies. A ring scores 100 (an air ring 200) times a chain multiplier (+0.25 per ring in a row, up to ×3, reset by a ring missed) and adds a power level; landed stunts score as in a race; finishing adds 10 per second left. Buoys still count for the power meter but can't disqualify. The best score per course is saved. Rings are judged by distance travelled, not course offset, which is near the end of the lap on the grid.

Results for the solo modes are `SoloResults` (rows of label and value; RETRY, COURSES, MAIN MENU).

## Ghosts

`GhostRecorder` stores, every physics tick, the model's transform (so stunts show), steer, lean, airborne and the stunt with its progress: 12 floats a tick, about 350 KB for a 2-minute run, zstd-compressed in `user://ghosts/<course>.ghost` with the rider's name and the craft's id. `GhostRider` plays it back on the Model node of that craft's scene, taken out of a new instance of the scene (`GhostRider.model_of`; the rest of the craft is freed before it enters the tree, so the ghost has no physics, wake, spray or sound). A ghost with no craft id, or one no longer in `Game.crafts`, rides `Race.craft_scene`'s model.

The model is drawn see-through (`ghost = true` on a `JetSkiModel`: alpha 0.38, a faint blue glow, no shadows, render priority 1 so the water doesn't draw over it) in step with the race clock, interpolated between ticks. Every race starts the wave clock at 0, so the ghost rides the water it was recorded on.

## Records

`game/records.gd`: `user://records.cfg`, a ConfigFile with the best race (with its lap-by-lap splits, `<course>_splits`), lap and stunt score per course, each with the rider's name and the craft's id (`<course>_race_rider`, `<course>_race_craft` and so on). Records and ghosts are kept per `CourseInfo.id`. The course select shows them as "(MARINA, PETREL)". Records and ghosts saved before craft ids were kept still load: the craft reads as "", the course select shows the rider alone, and the ghost rides the default model; the ghost format kept version 1 for that reason. Options' CLEAR RECORDS (press twice) deletes them. gdh runs keep `user://` in their own folder, so tests never touch a player's records.

## Tests

`menu_flow` (every screen and back, by keyboard), `menu_focus_pointer`, `mode_championship` (races, points, the champion, seed 4's forecasts), `mode_time_trial` (records and ghost saved, the ghost riding beside a repeat run, the lap-record call), `mode_stunt`, `quick_race_weather`, `ghost_chosen_craft` (Koa sets both Gull Cove records on the Petrel through the menus; the ghost rides the Petrel's model in Koa's colours), `records_before_craft` (a save from before craft ids, in `test/fixtures/records_before_craft`), `time_trial_craft`, `craft_choice`.
