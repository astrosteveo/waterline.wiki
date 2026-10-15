# Races

How a race runs: the grid, the clock, the rules, the HUD and the results. See also [Courses](Courses) (gates and progress), [Computer riders](Computer-Riders) and [Game modes](Game-Modes).

## How a race works

`Race` (`race/race.gd`, `race/race.tscn`) loads the course, spawns the player's craft (with a `PlayerInput`) and one computer rider per opponent, each in a grid slot, holds them there during a 3 s countdown (`JetSki.hold()`: a spring to the slot, engine idle) and then, every physics tick (priority 50, after the riders' input), tracks each racer, judges gate crossings, counts laps and sorts the racers by distance travelled into places. `RacerState` holds a racer's progress, laps and lap times, buoys passed and missed, stunt points and its place.

- **Timing.** The race clock counts physics ticks from "go", and a crossing is placed inside its tick by interpolating the movement, so lap times don't depend on the frame rate.
- **Reset (R)** calls `Race.rescue()` through `JetSki.reset_handler`: the craft goes back on the course at its current offset, facing along the course, stopped, at the first spot with nothing solid (scenery, buoys, other craft) within 3 m: where it was across the course, else the centre line, else either side, else up to 30 m further on. Gate checks pause for two ticks so the jump isn't read as a crossing. Reset waits while the rider is off the craft.
- **Wrong way:** moving against the course faster than 1.5 m/s for 1 s shows WRONG WAY.
- **`Race.place_racer(racer, offset, lateral, speed, backwards)`** puts a racer anywhere on the course with a given speed, for tests; its distance is set to that offset in its current lap. `Race.autopilot(racer, skill)` puts the computer in charge of any racer.
- **Pause** (`PauseMenu`: Escape, P, gamepad Start): RESUME, RESTART, OPTIONS, QUIT TO MENU; engine sounds pause with the game.

## Rules

`RaceRules` (`race/race_rules.gd`, values in `race/rules/default_rules.tres`):

| Rule | Value | Why |
|---|---|---|
| Power levels | 5 | As in the original. Each buoy passed on its marked side adds one, and so does a landed stunt (`stunt_power`); a miss (wrong side or skipped) empties the meter. Crashes leave it as it is. |
| Thrust per level | 1.00, 1.07, 1.14, 1.22, 1.30, 1.38 | Top speed grows with about the square root of the thrust: 59 km/h at level 0, 69 km/h at level 5 (+17%) on open water; 57 and 68 km/h on Gull Cove's start straight. Enough to matter, not so much that the hairpin becomes impossible at full power. |
| Disqualification | 5 misses in a race | As in the original. The race ends for that racer (for the player the results come up), no more buoys are judged, the clock stops. |
| Catch-up | ±5% thrust at 120 m behind or ahead of the player | Computer riders only. Keeps the pack within reach without the player noticing a push. |

A clean lap of Gull Cove with the test driver fills the meter by the fifth buoy and laps in 43.45 s, against 44.8 s with no power.

## HUD

`RaceHud`, built in code: place (1st/4), lap, race time and each lap's time (best marked), speed, the power meter (`PowerMeter`: slanted segments filling yellow to red, flashing as a level is gained, pulsing at max), missed buoys out of five, the countdown, and short calls (NICE, MAX POWER, MISSED BUOY with "2 LEFT" near disqualification, LAP 2, FINAL LAP, FINISH, DISQUALIFIED, stunt calls, WIPEOUT) in the upper third, clear of the rider. `GateMarker` floats an arrow over the player's next buoy pointing to its passing side, in the buoy's colour. The [Announcer](Effects-and-Sound#announcer) calls the race across the top.

## Results

`ResultsScreen` opens 3.3 s after the player finishes or is disqualified (after the FINISH call has faded): each rider by place with total time and best lap, the player's row in yellow; riders still out show RACING and fill in as they finish; DQ for disqualified riders. Quick race: RACE AGAIN, COURSES, MAIN MENU. A championship adds a POINTS column and CONTINUE. The focused button takes ui_accept, so a gamepad works. After finishing, a computer rider rides on at 70% throttle, and the computer takes the player's craft round at the same pace.

## Command line

The race scene runs on its own (`--scene res://race/race.tscn`: a quick race on Gull Cove as Marina). Arguments after `--`:

| Argument | Does |
|---|---|
| `--rider NAME`, `--craft ID`, `--course ID` | choose the rider, craft and course |
| `--mode NAME` | `quick_race`, `championship`, `time_trial` or `stunt` |
| `--laps N` | the number of laps |
| `--weather ID`, or `--weather A,B --weather-lap N --weather-time S` | the weather, or a change to another at lap N over S seconds (not in time trials or stunt runs) |
| `--no-opponents` | race alone |
| `--watch` | the computer rides the player's craft too; Tab or the right shoulder button moves the camera from rider to rider, with the HUD and buoy arrow following that rider |

## Tests

`race_power`, `race_disqualify`, `race_crash`, `race_stunts`, `race_opponents` (riders, line, places), `race_results` (rows, RACE AGAIN), `race_waves`, `race_weather`. Single-racer scenarios start with `-- --no-opponents`; those that teleport past buoys turn disqualification off.
