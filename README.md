# CRT — BLiMS Flight Computer

**Cornell Rocketry Team** — Brake Line Manipulation System (BLiMS)

Autopilot flight computer for BLiMS, a steerable parachute recovery system that uses two servo motors to pull brake lines and steer the payload back to the launch site after rocket separation. Runs on an Arduino Mega and manages the full flight lifecycle — from pre-launch GPS lock through powered ascent, parachute deployment at ~1000m, steered glide navigation back to the launch coordinates, and landing.

---

## What it does

BLiMS separates from the rocket after motor burnout and deploys a steerable parachute at ~1000m AGL. Two servo motors pull the left and right brake lines of the parachute to steer the payload. The flight computer uses GPS to navigate back to the exact coordinates recorded at launch (so the landing target is always the same as the takeoff point, regardless of where the rocket flies).

The software has five main jobs:

1. **Read sensors** — GPS position/velocity, barometric pressure/altitude, and 9-axis IMU (accelerometer, magnetometer, gyroscope)
2. **Fuse sensor data** — blends barometer and GPS altitude into one weighted estimate that degrades gracefully if either sensor fails
3. **Track flight phase** — a state machine moves through 7 stages and decides when to deploy, navigate, or recover
4. **Control servos** — pulls left/right brake lines via PWM servos to steer the parachute toward the launch site
5. **Log telemetry** — writes GPS data to an onboard SD card throughout the flight

---

## Flight phases

| # | Phase | Description |
|---|-------|-------------|
| 0 | Init | Waits for GPS fix, initializes sensors and moving averages |
| 1 | Launch Mode | On the pad, monitoring for liftoff (positive vertical speed) |
| 2 | Booster | Powered ascent — monitors for motor burnout/descent |
| 3 | Drogue | Unpowered descent — waits for parafoil deployment at ~1000m AGL |
| 4 | Main | Steered glide — pulls brake lines to navigate back to launch coordinates |
| 5 | Spiral | Detects and recovers from spiral/spin condition |
| 6 | Landed | Post-landing state |

---

## Hardware

| Component | Purpose | Interface |
|-----------|---------|-----------|
| Arduino Mega | Main controller | — |
| Adafruit 10-DOF IMU | Accelerometer, magnetometer, gyro, barometer | I2C |
| Adafruit BMP085 | Barometric pressure / altitude | I2C (via 10-DOF) |
| TinyGPS+ module | GPS position, velocity, heading | Serial1 @ 9600 baud |
| PWM Servos (x2) | Left and right parachute brake lines | Pins 9, 10 |
| RC Receiver (x3 ch) | Manual override input | Pins 24, 26, 28 |
| SD card module | Telemetry logging | SPI, CS pin 53 |

---

## Project structure

```
crt-code/
├── src/
│   ├── main.hpp                  # Top-level setup/loop orchestration
│   ├── sensors/
│   │   ├── altimiter.hpp         # Barometric altitude & vertical speed
│   │   ├── gps.hpp               # GPS parsing, health checks, getters
│   │   └── mergedposition.hpp    # Weighted sensor fusion (GPS + baro)
│   ├── control/
│   │   ├── flight_phase.hpp      # 7-stage flight state machine
│   │   ├── servos.hpp            # PWM servo output (pins 9, 10)
│   │   └── transmitter.c         # RC receiver input (pins 24, 26, 28)
│   └── logging/
│       └── print_gps_data.hpp    # SD card telemetry logging
├── programs/
│   ├── fullTest                  # Integrated test sketch (SD + GPS + RC)
│   └── L1_BLims_Test_Launch      # Flight-ready sketch with GPS validity checks
└── data/
    └── launch.TXT                # Recorded flight data — May 11, 2023
```

---

## Source files

### `src/main.hpp`
Top-level orchestration. Defines `setup()`, `flight_loop()`, `get_data()`, and `decisions()`. Currently stubbed — intended to tie all modules together into a single Arduino sketch.

### `src/sensors/altimiter.hpp`
Interfaces with the Adafruit 10-DOF board (BMP085 barometer + LSM303 IMU). Uses multiple moving average filters to smooth altitude, vertical speed, and pressure readings. Key functions:
- `altInit()` — initialize sensor and moving averages
- `alt_set()` / `alt_update()` — update altitude readings
- `alt_vspeed()` — compute vertical speed from altitude change over time
- `alt_get()` — return current smoothed altitude

### `src/sensors/gps.hpp`
Reads NMEA sentences from a TinyGPS+ module on `Serial1`. Provides position, velocity, heading, satellite count, and HDOP. The home/target coordinates are initialized at launch to the GPS fix recorded on the pad — so the system always navigates back to the exact takeoff point. Key functions:
- `getLatitude()`, `getLongitude()`, `getAltitude()`, `getVelocity()`, `getCourseOverGround()` — data getters
- `ishorzHealthy()` / `isVertHealthy()` — validate GPS fix is recent (< 1000ms) and accurate (HDOP < 2)

### `src/sensors/mergedposition.hpp`
Sensor fusion layer. Combines barometer and GPS altitude using dynamic weighting based on each sensor's reliability. Outputs `merged_alt` and `merged_vspeed` for use by the flight state machine. Key functions:
- `position_setup()` — initialize moving averages
- `cmpt_fusion()` — recompute weighted altitude and vertical speed
- `cmpt_vertical_state()` — flag when new readings are available

### `src/control/flight_phase.hpp`
State machine that drives all flight decisions. `fs_Switch()` is called every loop and dispatches to the correct phase handler based on `flight_mode`. Transitions are triggered by vertical speed thresholds, GPS health, deployment flags, and spiral detection.

### `src/control/servos.hpp`
Controls the two PWM servos that pull the left and right parachute brake lines via the `PWMServo` library. Pulling a brake line increases drag on that side, turning the parachute. Maps PWM values (1000-2000 us) to servo angles (0-180 degrees). Key functions:
- `servo_setup()` — attach servos to pins 9 and 10
- `calc_servo()` — compute steering command from autopilot state and flight mode (stubbed)
- `update_servo_cmd()` — write commands to servos at a configurable frequency

### `src/control/transmitter.c`
Reads three RC receiver channels (pins 24, 26, 28) for manual override. **Note: this file contains syntax errors and is incomplete** — missing a semicolon on line 21 and has an invalid function definition on line 30.

### `src/logging/print_gps_data.hpp`
Extends GPS functionality with SD card logging. Writes a tab-separated line of GPS data each loop iteration. SD card uses SPI with chip-select on pin 53, logging to `test.txt`.

### `programs/fullTest`
Integrated test sketch. Combines GPS logging and RC transmitter reading, writes to SD card for up to 50 loop iterations. Good for bench testing the full data pipeline.

### `programs/L1_BLims_Test_Launch`
Flight-ready sketch used for BLiMS test flights (L1 = Level 1 rocketry certification flights). Similar to `fullTest` but runs indefinitely (`while(true)`) and only writes to SD when GPS has a valid fix (`locAge > -1` or `satNum > 0`). Used for the May 2023 test launch.

---

## Data

### `data/launch.TXT`
Telemetry log from the **May 11, 2023 test launch** (L1 certification attempt). Tab-separated columns:

```
satellites | fix | latitude | longitude | HDOP | date | time | course | altitude | velocity | direction | distance_to_home_km | course_to_home
```

Logged at approximately 1 Hz starting at 13:24:30. Contains GPS track for the full flight from launch to recovery.

---

## Dependencies

| Library | Used in |
|---------|---------|
| `TinyGPS++` | gps.hpp, print_gps_data.hpp |
| `PWMServo` | servos.hpp |
| `movingAvg` | altimiter.hpp, mergedposition.hpp |
| `Adafruit_Sensor` | altimiter.hpp |
| `Adafruit_10DOF` | altimiter.hpp |
| `Adafruit_LSM303_U` | altimiter.hpp |
| `Adafruit_BMP085_U` | altimiter.hpp |
| `Adafruit_L3GD20_U` | altimiter.hpp |
| `SD` | print_gps_data.hpp, fullTest, L1_BLims_Test_Launch |

---

## Status

Most sensor and control modules are **stubbed** (function signatures and comments present, implementations empty). The GPS module and SD logging are fully implemented. `transmitter.c` has compilation errors and needs to be fixed before use.

| Module | Status |
|--------|--------|
| GPS reading & logging | Complete |
| Barometric altimeter | Stubbed |
| Sensor fusion | Stubbed |
| Flight state machine | Stubbed |
| Servo control | Partial (setup + write complete, `calc_servo` stubbed) |
| RC transmitter input | Incomplete (syntax errors) |
| Main loop integration | Stubbed |
