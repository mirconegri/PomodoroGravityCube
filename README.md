# Pomodoro Gravity Cube

[![Arduino](https://img.shields.io/badge/Platform-Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **[Visit the project website](https://pomodorogravitycube.mirconegri.com)**

A buttonless Arduino-based Pomodoro timer housed in a handcrafted wooden shell. The device reads its own orientation via an accelerometer — flipping it to a different face starts a different countdown. No buttons, no touchscreen, no app required.

Built as an alternative to software timers that compete for screen real estate and attention. A physical object on a desk, showing only a small OLED countdown and an RGB LED state, is a more effective focus anchor than yet another browser tab or phone notification.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack and Hardware](#tech-stack-and-hardware)
- [Design Decisions](#design-decisions)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Configuration and Environment](#configuration-and-environment)
- [Contributing](#contributing)
- [License](#license)

## Overview

### Preview

The images below are renders of the 3D model and screenshots of the circuit simulation, not photographs of the finished cube.

| 3D Model, Side View | Panels and Exploded View |
|:---:|:---:|
| <img src="assets/side.png" alt="3D model, side view" width="400"/> | <img src="assets/front.png" alt="Panels and exploded view" width="400"/> |
| **3D Model, Rear View** | **Top-Down Layout** |
| <img src="assets/back.png" alt="3D model, rear view" width="400"/> | <img src="assets/up.png" alt="Top-down layout" width="400"/> |

### Cube States

| State | Trigger | OLED | LED |
|:---|:---|:---|:---:|
| Timer Active | Face 1/2/3/4 detected — sets 5, 15, 25, or 45 min | Countdown | Solid green |
| Warning | 30 seconds or less remaining | Countdown | Blinking yellow |
| Time's Up | Countdown reached zero | `FINITO!` | Blinking red |
| Paused | Z-axis component above `7.0` m/s² (screen face up) | `PAUSA` | Solid blue |
| Idle | Only before the first recognized face after power-on | `GIRA IL CUBO` | Off |

A face is recognized when one acceleration component passes the `7.0` m/s² threshold (signs as wired and mounted in the sketch):

| Detected component | Face | Result | OLED rotation |
|:---|:---:|:---|:---:|
| `x > 7.0` | 1 | 5 min countdown | 1 (90°) |
| `x < -7.0` | 2 | 15 min countdown | 3 (270°) |
| `y > 7.0` | 3 | 25 min countdown | 2 (180°) |
| `y < -7.0` | 4 | 45 min countdown | 0 |
| `z > 7.0` | 0 | Pause | 0 |

The sixth orientation (`z < -7.0`, screen face down) has no branch in the sketch, and neither does a tilt where no component passes the threshold: the state does not change — a running timer keeps counting, a paused timer stays paused, and `FINITO!` stays up — while the OLED rotation falls back to 0 until a face is detected again.

| Timer Active | Warning | Time's Up | Paused | Idle |
|:---:|:---:|:---:|:---:|:---:|
| ![Green](assets/verde.png) | ![Yellow](assets/giallo.png) | ![Red](assets/rosso.png) | ![Blue](assets/blu.png) | ![Off](assets/spento.png) |

Circuit-simulation screenshots of the five LED states. In the idle shot the OLED is blank; the firmware idle screen reads `GIRA IL CUBO`.

### Live Simulation

No hardware required to test the firmware. The linked Wokwi project runs the same sketch as `src/cubo_pomodoro.ino`:

**[Run the Virtual Prototype on Wokwi](https://wokwi.com/projects/466522637641408513)**

In the simulation: start the simulation, select the MPU6050 sensor block, and move its X/Y/Z axis sliders past the `7.0` m/s² threshold — for example Y above `7.0` for the 25-minute face, or Z above `7.0` to pause — and watch the OLED and LED react.

## Features

- Buttonless operation — physical orientation is the only input, read from the MPU6050 accelerometer once per loop cycle
- Four preset countdowns mapped to faces: **5, 15, 25, and 45 minutes**
- Pause face (Z-axis up) freezes the countdown without resetting — flip back to the same face to resume where it left off; flip to a different timer face to start that duration instead
- OLED rotation follows the detected face (see the table above) and falls back to 0 when no face is detected
- RGB LED feedback, switched on/off digitally (no PWM): solid green (running), blinking yellow (last 30s), blinking red (done), solid blue (paused), off (idle, before the first face)
- Delta-time countdown via `millis()`, so the loop pacing does not accumulate timing error
- No buzzer, sleep mode, hysteresis, debounce, or battery monitoring in the firmware: the cube signals only through the OLED and the LED

## Tech Stack and Hardware

**Firmware**

- Language: C++ (Arduino framework, `.ino`)
- Libraries: `Wire.h`, `Adafruit_MPU6050`, `Adafruit_Sensor`, `Adafruit_GFX`, `Adafruit_SSD1306`

**Hardware**

| Component | Spec |
|---|---|
| Microcontroller | Arduino Nano or Pro Micro (the sketch itself is board-agnostic; the I2C pins differ, see Getting Started) |
| Motion Sensor | MPU6050 — 6-axis accelerometer and gyroscope, I2C (only the accelerometer is used) |
| Display | SSD1306 OLED, 128×64, I2C at address `0x3C` |
| Visual Feedback | RGB LED (common cathode) + 3× 330Ω resistors, driven as plain digital outputs |
| Power Management | TP4056 LiPo charging module (hardware only; the firmware does not manage charging) |
| Power Source | 3.7V LiPo battery |
| Enclosure | Custom handcrafted wooden shell |

## Design Decisions

**Why no buttons?** Physical buttons require deliberate action — you press them because you decided to. Orientation-based input is lower friction for mode switching and naturally maps to a cube's faces in a way that's instantly learnable without documentation. In practice, flipping the cube to start a new session creates a small physical ritual that reinforces the focus intent.

**Why `millis()` delta time, with a `delay(100)` at the end of the loop?** The countdown subtracts the elapsed `millis()` delta each cycle instead of counting loop iterations, so the pacing does not accumulate timing error. The `delay(100)` paces the loop: the accelerometer is sampled roughly every 100 ms, plus the sensor and display update time, which is fast enough to catch a flip without busy-polling. (Setup also uses a one-off `delay(1500)` while showing `CUBO OK!`.)

**Why an acceleration threshold of `7.0` m/s²?** This value was determined empirically during testing on the specific enclosure. A face registers only when one axis component passes `7.0`, so incidental tilts while moving the cube across a desk don't trigger a timer switch. It is a single threshold with no hysteresis band and no debounce: the first loop cycle past `7.0` on an axis selects that face. If you rebuild this with a different enclosure or mount the sensor differently, you may need to retune the value in the five comparisons in `loop()`.

## Project Structure

```
PomodoroGravityCube/
├── src/
│   └── cubo_pomodoro.ino   # Firmware — orientation, timer logic, OLED and LED output
├── assets/
│   ├── back.png
│   ├── blu.png
│   ├── front.png
│   ├── giallo.png
│   ├── rosso.png
│   ├── side.png
│   ├── spento.png
│   ├── up.png
│   └── verde.png
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

## Getting Started

### Prerequisites

- [Arduino IDE](https://www.arduino.cc/en/software) (1.8+ or 2.x). There is no PlatformIO configuration in this repository
- Hardware components listed above, wired to the microcontroller
- The following libraries installed via the Arduino Library Manager:
  - `Adafruit MPU6050`
  - `Adafruit Unified Sensor`
  - `Adafruit GFX Library`
  - `Adafruit SSD1306`

### Installation

```bash
git clone https://github.com/mirconegri/PomodoroGravityCube.git
cd PomodoroGravityCube
```

Wire both I2C modules to the same bus, and the RGB LED to three digital pins through 330Ω resistors (common cathode to GND). The LED is switched with `digitalWrite`, so the pins do not need to be PWM-capable:

| Signal | Arduino Nano | Pro Micro |
|:---|:---:|:---:|
| I2C SDA (MPU6050 + SSD1306) | A4 | 2 |
| I2C SCL (MPU6050 + SSD1306) | A5 | 3 |
| Red LED (`pinRosso`) | D5 | D5 |
| Green LED (`pinVerde`) | D6 | D6 |
| Blue LED (`pinBlu`) | D9 | D9 |

The circuit-simulation screenshots in the Preview show the Nano wiring. Open `src/cubo_pomodoro.ino` in the Arduino IDE, select your board and port, and upload. On power-on the OLED shows `CUBO OK!` for about 1.5 seconds, then `GIRA IL CUBO` until the first face is detected; diagnostics go to the serial monitor at 9600 baud. If the OLED or the MPU6050 does not answer at startup, the firmware lights the red LED and halts (the MPU6050 case also shows `No MPU!`).

## Usage

Once powered on, the OLED shows `GIRA IL CUBO` with the LED off until the first face is detected. Then:

- **Flip to Face 1, 2, 3, or 4** → starts a 5, 15, 25, or 45-minute countdown
- **Flip to Z-axis up (screen face up)** → pauses the current timer without losing progress (`PAUSA`, solid blue). As the very first face it shows `PAUSA` even though no timer is running yet
- **Flip back to the same timer face** → resumes from where it paused
- **Flip to a different timer face mid-session** → starts a fresh countdown for the new duration
- **Tilt the cube or turn the screen face down** → nothing changes: a running timer keeps counting, a paused one stays paused
- **When the display shows `FINITO!`** → flip to a *different* timer face to start a new session. Returning to the same face — directly, or via the pause face — brings `FINITO!` back instead of restarting that duration

## Configuration and Environment

No environment variables or configuration files. The tunable values live in `src/cubo_pomodoro.ino`, some as named constants and some inline:

| Value | Current setting | Where |
|---|---|---|
| `pinRosso`, `pinVerde`, `pinBlu` | `5`, `6`, `9` | Named constants at the top of the sketch |
| Per-face durations | 5 / 15 / 25 / 45 min | Inline in the `switch (facciaAttuale)` block |
| Acceleration threshold | `7.0` m/s² | Inline in the five face-detection comparisons in `loop()` — tune if mounting differs |
| Warning threshold | 30 s remaining | Inline comparison against `30000` ms |
| Blink interval | 500 ms | Inline, `(millis() / 500) % 2` |
| Loop pacing | `delay(100)` | End of `loop()` |
| OLED | 128×64, I2C address `0x3C`, no reset pin | `SCREEN_WIDTH`/`SCREEN_HEIGHT` defines and `display.begin(...)` |
| Serial diagnostics | 9600 baud | `Serial.begin(9600)` in `setup()` |

## Contributing

Contributions are welcome — firmware improvements, alternative enclosure designs, or wiring variants. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute.

For bugs or ideas, open an [Issue](https://github.com/mirconegri/PomodoroGravityCube/issues).

Maintained by **Mirco Negri** — Computer Science @ UniTrento.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
