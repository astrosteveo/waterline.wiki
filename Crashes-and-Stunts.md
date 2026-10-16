# Crashes and stunts

What throws the rider off, how the rider gets back on, and how stunts and landings are judged and scored. The numbers are in the Crashes, Remount and Stunts groups of `JetSkiTuning`. See also [Jet ski](Jet-Ski).

## Crashes

`JetSki` detects crashes in `_integrate_forces` while the rider is aboard and in control, and throws the rider off on the next tick. The reasons (`JetSki.last_crash_reason`):

- **impact:** a contact whose impulse changes the craft's speed by more than `crash_impact_speed` (7 m/s) against scenery, or `crash_craft_impact_speed` (9 m/s) against another craft. Contacts with walls and floating things (buoys, crates) never count, nor do contacts on the hull's underside (contact normal within 45° of the craft's up: riding up a ramp or a beach). A head-on pillar hit at 54 km/h measures 15.8 m/s.
- **nose_dive / landed_on_side / landed_sideways:** judged at the first touchdown after at least 0.3 s in the air (`JetSki.last_landing` keeps the numbers): nose more than `crash_landing_pitch` (25°) below the water surface, rolled over 55° or upside down, or moving over 75° away from where the nose points above 8 m/s. Clean ramp landings come in 12–23° nose up; holding a full forward lean through a ramp jump lands 27–35° nose down and crashes. The air control delay keeps a carving hop above −16°, so normal riding stays clear.
- **capsized:** upside down in the water for 0.35 s.
- **stunt_failed:** see below.

No false crashes in 20 s heading into open water's steep swell at power 0 and 5, 20 s of carving hops, clean ramp jumps, a lap, wall scrapes or buoy hits. Holding a forward lean straight into the steepest swell for 20 s crashes (nose first), which is the rule working: lean back or stay neutral in the air.

## Remounting

The rider goes through `JetSki.rider_state`:

1. **THROWN:** flies on at 65% of the craft's speed from before the impact, plus 3 m/s up and 4 m/s sideways, tumbling; a ray stops the rider at rocks and walls.
2. **SWIMMING:** comes up for 0.6 s, then swims at 2 m/s to the nearest boarding point (a `BoardingPoints` marker: either side of the seat or behind the stern).
3. **MOUNTING:** a 0.9 s climb; an upturned craft is turned upright.
4. **ABOARD.**

Without its rider the craft's engine cuts out, it brakes at 1.1/s and drifts gently toward the swimmer. After 7 s in the water the rider climbs on wherever the craft is. Reset (R) is ignored while the rider is off the craft, so it can't cut the penalty short.

A crash at 55 km/h on open water costs about 4.7 s (71 m less in 12 s at full throttle; control returns 3.45 s after the crash). A hit that drops the rider beside the craft costs less (control back in 1.4–2 s, but the craft is stopped).

The model (`JetSkiModel`) keeps the rider's parts under their own node; `set_rider(mode, pelvis, blend)` places the rider's pelvis in the world while off the craft, with tumbling, swimming (crawl strokes) and climbing poses blended from joint positions. The parts and how the limbs bend are in [Riders and craft](Riders-and-Craft#the-riders-bodies).

## Stunts

The `stunt` action pressed in the air (after `stunt_min_air_time`, 0.08 s) starts a stunt; the direction held as it goes down picks it (`JetSki.stunt_for`, from the raw axes so a key pressed with it counts):

| Direction | Stunt | Time | Points |
|---|---|---|---|
| steer left or right | barrel roll that way | 0.75 s | 100 |
| lean back | backflip | 0.8 s | 150 |
| lean forward | handstand | 0.8 s | 120 |
| none | spin (a flat 360°) | 0.7 s | 80 |

The rider can't steer or lean while a stunt runs; a second stunt can follow the first in the same jump. Two in one jump score ×1.5, three ×2; an untidy landing scores half.

- **The model turns, not the body.** A roll, flip or spin turns the `Model` node about `JetSki.stunt_pivot` (the `StuntPivot` marker, between hull and rider), easing in and out (`p - sin(2πp)/2π`); the rigid body keeps its air attitude. Driving the body through 360° in under a second fought the air control and the camera, and a body rolled 180° at touchdown would be judged by the physics, not the stunt. The handstand is the rider's own pose (`JetSkiModel.set_stunt`). A replacement model only needs `set_stunt(stunt, progress)` for the handstand; the turn works on any model.
- **Timing.** A ramp jump on Gull Cove gives 0.85–1.25 s of air (waves and power), so any one stunt fits if started within about 0.1–0.2 s of the lip; two need more air (Ebb Reef's ramps at low tide, big swells). At 0.9 s a backflip or handstand started at the first moment still landed untidy on a third of the shorter jumps; at 0.8 s, ten such jumps (1.00–1.27 s of air) all landed clean.
- **Touchdown mid-stunt.** A roll, flip or spin within `stunt_landing_tolerance` (45°) of finished, or a handstand past 85%, counts: the model finishes the turn in 0.12 s and the landing is at least untidy. Otherwise the rider is thrown off (`stunt_failed`).

## Landings

`JetSki._judge_landing` judges every landing after `crash_landing_air_time` (0.3 s) of air or any stunt:

- **Failed:** the crash rules above, plus `stunt_failed`.
- **Clean:** nose between 8° down and 28° up against the water, roll under 15°, slip under 20°; no speed lost. Clean ramp landings come in 12–23° nose up, so 28° leaves room.
- **Untidy:** anything between. "Badness" is how far the worst measure is from its clean limit toward its crash limit (nose up: 25° past the limit), and the craft loses 8% (just past clean) to 35% (nearly a crash) of its speed through the water at once. Holding lean forward for 0.33 s of a ramp jump lands 1° down (clean), 0.5 s lands 21° down (untidy, 28% lost), 0.67 s lands 26° down (crash).

`JetSki.landed(quality, stunts, points)` reports every judged landing. `Race` adds the points to `RacerState.stunt_points` and, in a race, adds `RaceRules.stunt_power` (1) power levels for a landed stunt, so stunts are worth the risk in a race (the original gives nothing for them outside stunt mode). The HUD calls "BARREL ROLL +100", "ROUGH" on an untidy one, "ROUGH LANDING" for an untidy landing without a stunt and WIPEOUT on any crash.

For how computer riders decide on a stunt, see [Computer riders](Computer-Riders).
