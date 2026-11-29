# TODO: Use axis data for MIDI velocity

## Findings from `hid-data/` and `test_data/with-axis/`

The four analog axes map to the four drum colors:

| Drum lane | Linux axis | `AxisData` index |
|---|---|---|
| Red / snare | `ABS_X` | 0 |
| Yellow / tom1 | `ABS_Y` | 1 |
| Blue / tom2 | `ABS_RX` | 3 |
| Green / tom3 | `ABS_RY` | 4 |

- Cymbals use the same axis as the tom of their color:
  - hihat -> yellow (`ABS_Y`, axis 1)
  - ride -> blue (`ABS_RX`, axis 3)
  - crash -> green (`ABS_RY`, axis 4)
- `axis2` / `axis5` are the trigger axes and stay at `-32767`; they are not used for pad velocity.
- When a tom and cymbal of the same color are hit together, the second hit is reported on `ABS_X` (axis 0):
  - `yellow-hihat` uses `ABS_Y` + `ABS_X`
  - `blue-ride` uses `ABS_RX` + `ABS_X`
  - `green-crash` uses `ABS_RY` + `ABS_X`
- Raw `hid-data` timing confirms the first hit keeps the color axis and the second same-color hit uses `ABS_X`.
- Different-color combos do not use `ABS_X` for the second instrument.

## Implementation

- [ ] Add axis constants:
  - `AXIS_RED = 0`, `AXIS_YELLOW = 1`, `AXIS_BLUE = 3`, `AXIS_GREEN = 4`, `AXIS_ALTERNATE = 0`.
- [ ] Add velocity helpers (suggested new file `velocity.go`):
  - [ ] `velocityFromAxis(v int) uint8`
    - use absolute value
    - ignore tiny noise (e.g. `|v| < 256`)
    - linear map `0..32767` -> `1..127`
    - fallback to `FULL_VOLUME` when there is no usable reading
  - [ ] Track per-note velocity and primary-axis ownership per color.
- [ ] Update `replay()` in `joystick.go`:
  - [ ] Parse `axis0:` ... `axis5:` lines into `joystick.State.AxisData`.
  - [ ] Buffer one state (buttons + axes) and flush it at the next record/duration/EOF.
  - [ ] Preserve existing `duration` sleep ordering.
- [ ] Update `BridgeStateHandler.Handle` in `joystick.go`:
  - [ ] Capture velocity for snare, tom1-3, hihat, ride, crash when they first become active.
  - [ ] First same-color instrument claims the color axis; the second uses `ABS_X`.
  - [ ] Handle hihat/ride announcement bits (`UNKNOWN_MASK`, `UNKNOWN_MASK2`, `YELLOW_CYMBAL_MOD_MASK`, `BLUE_CYMBAL_MOD_MASK`).
  - [ ] Reset captured velocities when the combo is dispatched.
- [ ] Replace `FULL_VOLUME` in note dispatch cases with the captured velocity for that note.
- [ ] Keep kick at `FULL_VOLUME` for now (no analog kick value in the data).
- [ ] Update `README.md`: remove the note that velocity is not supported.

## Tests

- [ ] Extend `testableNotePlayer` in `joystick_test.go` to record velocities.
- [ ] Add expected velocity tests using `test_data/with-axis/`:
  - [ ] snare: `17369` -> 67
  - [ ] tom1: `7985` -> 31
  - [ ] tom2: `23155` -> 90
  - [ ] tom3: `28236` -> 109
  - [ ] hihat: `12854` -> 50
  - [ ] ride: `7844` -> 30
  - [ ] crash: `12924` -> 50
- [ ] Add same-color combo checks:
  - [ ] `green-crash`: tom3 from `ABS_RY` -> 50, crash from `ABS_X` -> 30
  - [ ] `blue-hihat`: tom2 keeps its earlier `ABS_RX` value -> 89, hihat -> 30
- [ ] Add a check that replay files without `axisN:` lines still produce `FULL_VOLUME` (100).

## Assumptions / caveats

- Linear `0..32767` -> `1..127` is the initial mapping; keep it in one function so it can be tuned.
- If no usable axis reading exists (e.g. `red-ride.txt` has no blue axis value), fall back to velocity 100 rather than silence.
- A triple combo using both the snare and the same-color alternate axis at once is ambiguous; fall back gracefully.
- Some hits briefly saturate to `32767`; this plan uses the value when the instrument is first recognized, not a peak-hold. Peak-hold can be added later if released velocities are too low.
