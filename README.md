# Spectre: CINEC WarriorBots 2023

**Winner, CINEC WarriorBots 2023**

Firmware for an autonomous maze-solving robot built for The WarriorBots, the CINEC Robotics Challenge 2023, Senior Category (12-20 years). The robot explores an unknown maze, remembers its walls, then takes the shortest route it has found.

<img src="docs/robot.jpg" alt="The robot with the winner's trophy beside the competition maze" width="480">

## How it works

1. **Explore.** The robot searches the 6 × 6 maze with a left-hand rule. Trémaux-style visit counts stop it from circling the same loop, and every wall it sees is saved to a map.
2. **Return.** When it reaches the goal cell, a flood fill over the map gives the shortest known route back to the start.
3. **Speed run.** It waits at the start until a hand is held in front of the sensor, then drives the flood-fill route to the goal. This repeats for further runs.

Side walls keep the robot centred: it balances between two walls, follows one when only one is present, and relies on its wheel encoders when there are none.

## Hardware

| Part | Use |
|---|---|
| Arduino Mega 2560 | Main controller |
| 3 ultrasonic sensors (left, front, right) | Wall detection |
| 2 N20 gear motors with encoders | Drive and cell-by-cell distance |
| Colour sensor | Reading floor markers |
| RGB LED and buzzer | Status |
| 3-cell LiPo battery | Power |

The robot was designed to measure 14.5 × 11.5 × 10.5 cm so that it can turn inside narrow passages. The colour sensor samples the floor in every cell, but the goal used for each run is the cell set in the code.

## Build and upload

Requires [PlatformIO](https://platformio.org). Library dependencies install automatically.

```bash
pio run -t upload
```

Set the goal cell in `loop()` in `src/main.cpp`. The maze size, pins and tuning values are in `lib/Variables`.

## Repository layout

| Path | Contents |
|---|---|
| `src/main.cpp` | Exploration, movement and run sequence |
| `lib/FloodFill` | Wall map and shortest-path search |
| `lib/Sonic`, `lib/Gyro`, `lib/Colour` | Sensors |
| `lib/PID`, `lib/MotorDriver` | Motion control |

## Team Spectre

Maliyadeva College, Kurunegala

- Malindu Bandara
- Nimesh Muthunayaka
- Kanchana Dissanayaka
- Dineth Sankalpa
