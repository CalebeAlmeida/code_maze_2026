# Rescue Maze Robot

Firmware for an autonomous robot built for the **Rescue Maze** robotics competition: it explores an unknown maze tile by tile, recognizes special floor tiles, finds "victims" on the walls with a camera and drops rescue kits next to them.

> [photo or short video of the robot here]
> [competition / result, if you want to mention it]

## What it does

- **Sensing:** 12 time-of-flight distance sensors through a multiplexer, BNO055 IMU for heading, wheel encoders for odometry, reflectance sensors to classify floor tiles (black, blue, red, silver).
- **Victim detection:** an **OpenMV camera** runs an image-classification model (trained with Edge Impulse) and reports victim type and confidence to the main board over I2C.
- **Navigation:** a finite-state machine for movement plus a **hybrid DFS/BFS** exploration strategy to map the maze and return to the start.
- **Actuation:** 4-motor drive with linear + turn mixing, servo that drops rescue kits by side and victim type, LED strip for status.
- **Calibration:** sensor offsets and color thresholds stored in EEPROM, with an on-robot calibration menu.

## Stack

C++ · Teensy 4.0 · PlatformIO · MicroPython (OpenMV) · Edge Impulse · I2C

## Structure

```
Teensy_code/
  lib/        one library per component (sensors, motors, calibration, navigation), each with README and example
  include/    config.h with pins and tuning constants
  src/        main.cpp
  docs/       architecture, concepts (EMA, DFS/BFS, FSM) and setup guides
Open_mv/            camera script and classification model
regional_base_V2/   earlier Arduino version of the robot code
```
