# AGRISEED
### Seed-Tape-Based Assisted Sowing System

**AGRISEED is an agricultural technology project designed to make seed placement more systematic through a motor-assisted seed-tape mechanism.**

The project focuses on a practical challenge in small-scale and conventional sowing: placing seeds at reasonably consistent intervals while reducing repetitive manual effort. The prototype concept uses seed tape with a target spacing of approximately **10 cm between seed positions**, supported by a motorized mechanism and an ESP32-based control system.

> **Achievement:** AGRISEED won the AGRITHON hackathon held at Dr. C. V. Raman University (CVRU), as reported by the project team. Add the event year, official result link, certificate, and photographs when available.

---

## Project at a glance

| Field | Details |
|---|---|
| Project name | AGRISEED |
| Domain | AgriTech, embedded systems, agricultural mechanization |
| Core idea | Motor-assisted seed-tape placement |
| Target seed spacing | Approximately 10 cm |
| Controller | ESP32 |
| Drive system | Four yellow geared DC motors |
| Motor driver | L298 motor-driver module |
| User feedback | LCD display |
| Sensor | IR sensor |
| Project achievement | Winner — AGRITHON, Dr. C. V. Raman University |
| Project lead / repository maintainer | Jaswant Prakash Tiwari |
| Exact event date / category | Add verified details |

## The problem

Manual sowing can be repetitive and time-consuming. Maintaining a consistent distance between seeds may also be difficult when planting over a long row, especially when the work depends on continuous manual placement.

Poorly controlled spacing can lead to uneven plant distribution. Seeds placed too close together may compete for available space, light, water, and nutrients, while inconsistent gaps can make crop management less predictable.

AGRISEED explores a simple, low-cost mechanized approach: use seed tape and a motor-assisted placement mechanism to help maintain a planned interval between seed positions.

## The AGRISEED approach

The project is built around **seed tape**, where seed positions are arranged at a planned interval. The prototype is designed to advance and place the tape using a motorized mechanism, with an intended seed-to-seed spacing of approximately **10 cm**.

The ESP32 acts as the controller for the motorized system. An L298 motor-driver module interfaces the controller with the DC motors. An LCD provides basic operating feedback, while an IR sensor supports sensing within the mechanism.

The precise function of the IR sensor and the assignment of each motor should be documented against the actual prototype rather than assumed.

## How the build works

### 1. Seed tape
Seeds are arranged along a tape at the intended interval. For this project, the target spacing is approximately 10 cm between seed positions.

### 2. Motorized movement and tape handling
The prototype uses four yellow geared DC motors. They provide powered movement and/or mechanical actuation for the seed-tape handling mechanism. The exact role of each motor should be shown in the final hardware diagram.

### 3. Motor control
The ESP32 sends control signals to the L298 motor-driver module, which interfaces with the DC motor system. The final wiring and motor grouping must match the actual electrical build.

### 4. Sensing
An IR sensor is included in the prototype. It can support detection or position-related feedback, depending on its mounting and actual use in the build. Document its exact purpose and detection behavior in the hardware notes.

### 5. User feedback
An LCD is included to provide basic system information. Add the exact displayed messages and operating states once confirmed from the running prototype.

### Conceptual operating flow

```text
 Seed tape with planned seed intervals
                  |
                  v
       Tape feed / placement path
                  |
                  v
        IR sensor feedback
                  |
                  v
        ESP32 control unit
                  |
                  v
          L298 motor driver
                  |
                  v
        Four geared DC motors
                  |
                  v
       Motor-assisted movement
                  |
                  v
       LCD status / user feedback
```

This is a functional overview, not a verified pin-level wiring diagram. The final architecture should reflect the actual motor assignments, sensor placement, and mechanical arrangement.

## Main components

| Component | Role in the project |
|---|---|
| ESP32 | Main controller for the prototype |
| Four yellow geared DC motors | Provide powered movement / actuation |
| L298 motor-driver module | Interfaces controller signals with DC motors |
| LCD display | Shows basic status or operating information |
| IR sensor | Provides sensing input; exact use to be documented |
| Seed tape | Holds seed positions at a planned interval |
| Mechanical feed / placement assembly | Advances and positions the seed tape |

See the [bill of materials](hardware/BILL_OF_MATERIALS.md) for the recorded components and fields still to confirm on the physical prototype. It is a working inventory, not a finalized purchasing list: exact models, driver-board quantity and power ratings remain to be verified.

## Why AGRISEED is useful

AGRISEED is intended to address practical sowing challenges:

- **More consistent spacing:** seed tape provides a planned interval, targeting approximately 10 cm between seed positions.
- **Reduced repetitive work:** a motor-assisted process can reduce the amount of manual effort needed to place seed tape along a row.
- **Time-saving potential:** mechanized feeding may help make repeated sowing tasks faster than fully manual placement.
- **More organized planting:** a defined tape layout can make seed placement easier to standardize.
- **Accessible prototyping:** the project uses commonly available embedded-system components such as an ESP32, DC motors, an L298 driver, an LCD, and an IR sensor.
- **Scope for further development:** the design can be extended with better sensing, calibrated feed control, field testing, and crop-specific tape spacing.

These are intended benefits. Actual time savings, spacing accuracy, seed-use reduction, and field performance must be established through controlled tests before numerical claims are made.

## Competition achievement

**Winner — AGRITHON**

**Dr. C. V. Raman University (CVRU)**

AGRISEED was recognized as the winning project at the university's AGRITHON hackathon, according to the project team's account. This achievement reflects the project's practical agricultural focus and its attempt to address a real sowing challenge through an embedded, motorized prototype.

Add the official result, certificate, event date, category, and presentation photographs in `assets/` when available.

## Project status and implementation accuracy

The project details recorded so far are:

**Known from the project build description**
- ESP32 controller
- Four yellow geared DC motors
- L298 motor-driver module
- LCD display
- IR sensor
- Seed-tape-based sowing concept
- Target seed spacing of approximately 10 cm
- AGRITHON winner at CVRU

**Still to document from the physical prototype**
- Exact ESP32 board variant
- Whether one or more L298 driver boards are used and how motors are grouped
- Motor-to-mechanism assignment
- IR sensor's exact function and mounting position
- LCD type, interface, and displayed messages
- Feed roller / guide / furrow-opening / covering mechanism, if present
- Power supply and battery ratings
- Actual measured spacing accuracy and field-test results

## Repository structure

```text
AGRISEED_GitHub_Repository/
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE-NOTICE.md
├── GITHUB_UPLOAD_GUIDE.txt
├── PUBLISHING_CHECKLIST.txt
├── docs/
│   ├── BUILD_AND_WORKING.md
│   ├── AGRITHON_ACHIEVEMENT.md
│   ├── TEST_AND_VALIDATION.md
│   ├── IMPACT_AND_LIMITATIONS.md
│   └── TEAM_AND_ACKNOWLEDGEMENTS.md
├── hardware/
│   ├── README.md
│   └── BILL_OF_MATERIALS.md
├── firmware/
│   └── README.md
├── assets/
│   └── README.md
└── demo_data/
    ├── README.md
    └── sample_spacing_log.csv
```

## Testing and validation

The next step is to test the real prototype and record:
- Actual seed-to-seed spacing over repeated placements
- Variation from the 10 cm target
- Tape feed consistency
- Motor performance under load
- IR sensor response and reliability
- LCD status behavior
- Power consumption and operating duration
- Performance on different soil and surface conditions, where safe and appropriate

See [`docs/TEST_AND_VALIDATION.md`](docs/TEST_AND_VALIDATION.md).

### Record spacing observations

Use the blank [sample spacing log](demo_data/sample_spacing_log.csv) to record each trial, date, target spacing, measured spacing, surface, tape type and notes. For a measured interval, absolute spacing error is `|measured spacing − target spacing|` in centimetres. The 10 cm entries are targets, not measured results. The template contains no completed performance data.

When summarizing real trials, report the number of measured intervals, mean and range of absolute spacing errors, test surface and tape type. For a manual-versus-prototype comparison, record row length, elapsed time and interruptions under comparable conditions. Keep unperformed tests marked `Not tested` rather than treating blank values as zero.

## About the project lead

**Jaswant Prakash Tiwari** is a B.Tech Computer Science & Engineering student at Dr. C. V. Raman University, Chhattisgarh, with interests in embedded systems, IoT, software development, and practical engineering solutions.

AGRISEED reflects an interest in applying accessible electronics and automation to an everyday agricultural task. The project was developed for student innovation and recognized as the winner of the AGRITHON hackathon at CVRU.

Add other contributors and their agreed roles in [`docs/TEAM_AND_ACKNOWLEDGEMENTS.md`](docs/TEAM_AND_ACKNOWLEDGEMENTS.md).

## Getting started

This repository contains project documentation and publication templates. The original firmware source and exact circuit / mechanical drawings have not been supplied for this packaging step, so they are not fabricated here.

To complete the technical repository:
1. Add the actual ESP32 firmware under `firmware/`.
2. Add real prototype photographs and the mechanism diagram under `assets/`.
3. Document the actual motor wiring, driver count, IR sensor use, and LCD interface.
4. Add the final mechanical design and seed-tape loading procedure.
5. Record repeatable spacing and field-test results.
6. Add the AGRITHON certificate or official result evidence if available.

## Safety and responsible use

- Keep motor power and logic power within the ratings of the selected components.
- Use appropriate protection for motors and power wiring.
- Disconnect power before changing wiring or servicing moving parts.
- Keep fingers, loose clothing, and cables away from rollers, gears, and moving mechanisms.
- Test on a controlled surface before field use.
- Do not claim suitability for every crop or soil condition without field validation.

## Intellectual property and reuse

This starter uses a conservative copyright notice rather than assuming that the project is open source. Confirm team ownership and contributor permissions before publishing source code, mechanical drawings, or design files. See [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md).

---

**AGRISEED — bringing consistency and accessible automation to seed-tape-based sowing.**

Updates on 22nd DEC
