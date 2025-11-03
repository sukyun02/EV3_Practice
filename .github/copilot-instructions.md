## Quick orientation — EV3 RobotC practice project

This repository contains small RobotC programs for LEGO EV3 used in course practice. The key files are C source files intended to be compiled with the ROBOTC toolchain and uploaded to an EV3 brick.

Key points an AI coding agent should know (concise):

- Language / runtime: RobotC for LEGO EV3 (not standard desktop C). There are no Makefiles or CI build scripts in this repo. Compile & upload is normally done with the ROBOTC IDE or whatever tool the developer uses to produce `.rbf` binaries. A prebuilt binary `smartSensor.rbf` is present.
- Main sources:
  - `PersonalProject.c` — main autonomy logic (sensor fusion, finish-line detection, navigation behaviors). This is the primary file to change for competition logic.
  - `ColorSensorDebug.c` — small utility that demonstrates reading the EV3 color sensor and printing ID/label; use it as an example for sensor debugging.
  - `week5_practice.c` — simpler practice program; useful for smaller, conservative changes or testing behaviors.

Patterns & project-specific conventions

- Hardware symbols are defined in `#pragma config(...)` at the top of each file. Typical names used in this repo:
  - Sensors: `ts` (touch), `gs` (gyro), `cs` (color), `ss` (ultrasonic)
  - Motors: `lm` (left motor), `rm` (right motor)
  - These short identifiers are used throughout the code; don't rename them unless you update the corresponding pragma.
- Color constants: files define numeric constants for color IDs (Black=1 ... Brown=7). Code relies on `getColorName(sensor)` returning these IDs.
- Debounce pattern: `updateConfirmedColorDebounce(int raw)` in `PersonalProject.c` is a small stateful debounce routine used before committing to a color reading. When modifying color-based logic prefer reusing or mirroring this pattern to avoid flakiness.
- Movement helpers: `go(int s)`, `goCM(float dist, int s)`, `convert(float dist)` encapsulate motor control and encoder math (wheel circumference assumptions are embedded in `convert` — update carefully if you change wheels).

Code examples to cite (use these in edits / tests):

- reading color and using the debounce: see `PersonalProject.c::task main` — it repeatedly calls `getColorName(cs)` then `updateConfirmedColorDebounce(color)` and then uses `confirmedColor` for decisions.
- sensor-driven branching: `while(getUSDistance(ss) < 50)` shows a simple proximity loop that beeps and backs up; use this as a pattern for obstacle handling.

Build / run / debugging notes (discoverable from repo contents):

- There are no automated build scripts. Typical developer flow is:
  1. Open the `.c` file in the ROBOTC IDE (or equivalent EV3 toolchain).
  2. Compile and Download/Upload to the EV3 brick from the IDE.
  3. Alternatively, use the included `smartSensor.rbf` if you just want to run the prebuilt binary.
- For simple local testing, use `ColorSensorDebug.c` on the brick to verify the color sensor mapping before touching `PersonalProject.c`.

Agent editing rules (what changes are safe / what to avoid):

- Safe: small logic fixes (typo fixes, refactor helper functions, make debounce timeout configurable), adding diagnostic printouts or LED feedback, adding comments and clearer names local to a file.
- Caution: altering `#pragma config(...)` lines, sensor/motor naming, or the wheel-circumference constant in `convert()` may require retesting on hardware; treat these as higher-risk changes and ask the user before applying.

Where to look next (helpful files):

- `PersonalProject.c` — primary algorithm. Inspect `updateConfirmedColorDebounce`, `convert`, `goCM`, and the main loop for finish-line behavior.
- `ColorSensorDebug.c` — copy-and-run helper to validate color sensor IDs and timings.
- `smartSensor.rbf` — prebuilt binary (useful if the user wants to run something immediately on the brick).

If anything is ambiguous or you need additional environment details, ask the user these quick questions:

1. Which toolchain do you use to compile/upload (ROBOTC IDE, other)?
2. Do you want me to change anything on the brick configuration (sensor/motor names) or only modify logic inside the files?
3. Would you like me to add small unit-style tests or simulation harnesses (note: RobotC-specific tests are typically manual on hardware)?

Please review this guidance and tell me any missing project-specific details or preferred workflows; I will iterate on the instructions file.
