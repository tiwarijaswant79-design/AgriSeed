# AGRISEED — Test and Validation Plan

The target seed spacing is approximately 10 cm. Record measured results rather than assuming the mechanism achieves the target every time.

## 1. Bench checks

- [ ] Verify ESP32 startup and control behavior.
- [ ] Verify motor-driver operation.
- [ ] Check each of the four motors individually and record its mechanical role.
- [ ] Verify IR sensor output at the intended detection point.
- [ ] Verify LCD status messages.
- [ ] Check motor and driver temperature during a safe, controlled run.
- [ ] Verify power supply voltage and current ratings.

## 2. Tape-feed checks

- [ ] Load the seed tape using the documented method.
- [ ] Check tape alignment and tension.
- [ ] Run repeated feed cycles.
- [ ] Record tape jams, slippage, tears, or missed detections.
- [ ] Confirm the IR sensor's actual event detection.

## 3. Seed-spacing measurement

Measure the distance between successive seed positions after the tape is placed.

| Trial | Target spacing | Measured spacing | Difference | Notes |
|---|---:|---:|---:|---|
| 1 | 10 cm | [ ] | [ ] | [ ] |
| 2 | 10 cm | [ ] | [ ] | [ ] |
| 3 | 10 cm | [ ] | [ ] | [ ] |
| 4 | 10 cm | [ ] | [ ] | [ ] |
| 5 | 10 cm | [ ] | [ ] | [ ] |

Calculate the absolute spacing error as:

`Absolute error = |measured spacing - 10 cm|`

Do not publish an accuracy percentage until enough repeatable measurements have been collected and the calculation method is stated.

## 4. Field evaluation

Where appropriate, compare the prototype with a manual method under similar conditions.

Record:
- Row length
- Soil and surface condition
- Tape type and seed type
- Time required
- Number of interruptions or jams
- Actual spacing distribution
- Operator effort observations
- Seed placement quality after covering / planting, if applicable

## 5. Reporting

Include the test date, prototype version, motor assignment, battery condition, operator, measured values, photographs, and limitations. Mark unperformed tests as `Not tested`.
