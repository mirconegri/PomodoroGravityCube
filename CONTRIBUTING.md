# Contributing to Pomodoro Gravity Cube

Contributions are welcome — firmware improvements, alternative enclosure designs, or wiring variants.

## How to contribute

1. Fork the repository.
2. Create a branch for your change (`git checkout -b feature/your-feature`).
3. Commit your changes with a clear message in English.
4. Open a Pull Request describing what you changed.

For bugs or ideas, open an [Issue](https://github.com/mirconegri/PomodoroGravityCube/issues).

## Guidelines

- Test firmware changes in the [Wokwi simulation](https://wokwi.com/projects/466522637641408513) when possible, and on real hardware when changing pin assignments or sensor thresholds. The repository has no PlatformIO configuration; the sketch builds with the Arduino IDE.
- If you change the LED pins, face durations, the acceleration threshold, or the face/state behaviour, update the face table, wiring table, and configuration table in `README.md` to match.
- Keep the device buttonless: do not add physical inputs without discussion.
