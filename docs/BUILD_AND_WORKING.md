# AGRISEED — Build and Working

## 1. Project concept

AGRISEED is a seed-tape-based assisted sowing project. Seeds are arranged along a tape at a planned interval, with the prototype targeting approximately 10 cm between seed positions.

The machine is designed to help feed and place the seed tape using a motor-assisted mechanism, reducing the need for continuous manual placement.

## 2. Main electronics

### ESP32 controller
The ESP32 is the main control unit. It receives sensor input and controls the motor-driver interface according to the firmware.

### Four yellow geared DC motors
The prototype uses four yellow geared DC motors for powered movement and/or mechanical actuation. The final documentation must identify which motor controls which part of the mechanism.

### L298 motor driver
The L298 module provides the motor-driving interface between the ESP32's control signals and the DC motor system. Document the exact driver-board model, number of boards, motor grouping, supply arrangement, and wiring from the actual prototype.

### IR sensor
An IR sensor is part of the prototype. Its precise purpose depends on its physical position and firmware logic. It may be used for detecting a marker, tape movement, or another event, but do not publish one of these as the actual function until confirmed.

### LCD
The LCD provides basic user feedback. Record the exact display type and the messages shown by the working prototype.

## 3. Mechanical / seed-tape process

The central agricultural idea is to use seed tape with a planned seed interval. The mechanism advances and places the tape so the pre-arranged seed positions can be laid along a row.

A final mechanical drawing should show:
- Seed-tape roll or holder
- Tape guide and feed path
- Feed roller or drive arrangement, if used
- Ground-contact / row placement arrangement
- Tape tension and alignment
- Any furrow-opening or covering mechanism, if present

Do not add a furrow opener, covering wheel, cutter, or other mechanical part to the public description unless it exists in the actual build.

## 4. Working sequence — functional overview

1. Load the prepared seed tape into its holder or feed path.
2. Position the prototype at the start of the intended row.
3. Power on the ESP32-based control system.
4. The controller and motor driver operate the motorized mechanism.
5. The tape is advanced and positioned by the mechanical assembly.
6. The IR sensor provides its configured feedback to the controller.
7. The LCD displays the system's configured status.
8. The operator monitors the process and intervenes when necessary.

Update this sequence to match the exact operator actions and control logic in the physical prototype.

## 5. Spacing principle

The target spacing recorded for AGRISEED is approximately **10 cm between seed positions on the tape**.

If tape feed is controlled by motor rotation, actual ground spacing can differ because of roller diameter, slip, tape tension, motor speed, and surface conditions. Verify spacing using physical measurements over repeated placements.

## 6. Details required for reproducibility

- ESP32 board model
- L298 board model and quantity
- Exact motor assignment
- IR sensor model and function
- LCD model and interface
- Battery / power supply specifications
- Pin mapping and wiring diagram
- Firmware version and library list
- Mechanical dimensions and tape specification
- Calibration procedure
