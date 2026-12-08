# Engineering Development Log & Technical Audit

> *Ground Rule #1: Document what broke, not just what worked.*

This log reconstructs how Team **TheF1Robotics (`#285`)** built, iterated on, and shipped the **MostWanted** robot across software and CAD, followed by an honest audit of the bugs and quirks present in the competition snapshot.

---

## 1. Reconstructed Engineering Timeline

| Timestamp (Local) | Artifact / Milestone | What Happened |
| :--- | :--- | :--- |
| **2026-10-31 09:27** *(16:24–16:26 UTC)* | **HexaNRL SDK `v1.5.0` & Controller `v1.6.0`** | Base NRL SDK built from upstream commit `db4bd4f1` (`libHexaNRL_static.a`, `libHexa*_static.a`, `controller_merged.bin`). |
| **2026-11-16 20:22** | [TestIMU.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TestIMU.cpp) | Early autonomous bring-up: `AutoLineFollow` (`AUTO`) written to test LSM6DSOX IMU telemetry alongside an external ARC8 UART1 line array (`9600` baud) and 2-servo arm/gripper. |
| **2026-11-17 01:20–01:30** | [nrl-project.json](file:///home/pranab/Downloads/hypecode/code/nrl-project.json), [platformio.ini](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/platformio.ini) | Project stamped as `f1_updated` (Team `#285`, `"f1"`, Channel `11`). First full PlatformIO build completed at `01:30`. |
| **2026-12-07 22:46** | [ishant_s code.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/ishant_s%20code.cpp) | Ishant built `RobotController` (`TELEOP`): 4-servo collision-safe sequencing (`S4/S1/S2` + `S3` toggle), `0x42` external ESP32-S3 I2C slave bridge on `D1/D3`, `BTN_RT` 30% precision mode, and green/orange NeoPixel status feedback. Compiled at `23:13`. |
| **2026-12-07 23:24** | [TeleOpAll.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp) | Refactored competition TeleOp created 38 minutes later: extracted `constexpr` servo bounds, remapped sequences to `LB`/`RB`/`DPAD_LEFT`, added `0.06f` stick deadband and a `1 kHz` buzzer toggle (`DPAD_UP`). Built into `firmware.bin` (`842,464` bytes). |
| **2026-12-07 23:27–23:40** | [cad/](file:///home/pranab/Downloads/hypecode/cad/) (12 STL files) | Final mechanical CAD exported: alignment baseplate, gear/servo baseplate assembly, brake block, top cover, gear, servo holder & horns, F1 side covers/pipes/spoiler, and payload block. |

---

## 2. "What Broke" — Known Bugs & Technical Debt Audit

Every item below was verified directly in the competition files (preserved unmodified in [code/RobotFirmware/opmodes/](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/) for historical accuracy). Fix these before the next match!

### 1. Duplicate Arm Sequence FSM Execution in `TeleOpAll.cpp`
- **Where:** [TeleOpAll.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp#L259-L316) and [TeleOpAll.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp#L342-L400)
- **What happened:** During the `23:24` refactor, the `if (armSeqStep != SEQ_IDLE)` state machine block was accidentally pasted **twice** inside `loop()`.
- **Impact:** When `elapsed >= 1500 ms` is reached on the first block, it advances `armSeqStep` and resets `armSeqStepTime = now`, so the second block normally sees `elapsed == 0` and skips—*unless* `millis()` ticks over by `SEQ_STEP_DELAY_MS` or gets refactored later.
- **Fix:** Delete the duplicate second block (`L342–L400`).

### 2. I2C `Wire` Bus Contention (`0x42` Slave vs Onboard IMU `0x6B`) in `TeleOpAll.cpp`
- **Where:** [TeleOpAll.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp#L192-L204) and [TeleOpAll.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp#L223-L224)
- **What happened:** `init()` configures `Wire.begin(0x42, DIGITAL_D1, DIGITAL_D3, 100000)` as an **I2C Slave** on `GPIO 35/37`, and then immediately calls `imu.begin(); imu.zeroHeading();` on the **same `Wire` peripheral** (`I2C_SDA=47`, `I2C_SCL=48`, master mode `0x6B`).
- **Impact:** Unlike [ishant_s code.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/ishant_s%20code.cpp#L9-L10), which explicitly noted *"this reuses the IMU's Wire controller, so the on-board IMU is not available while this opmode runs"*, `TeleOpAll.cpp` tries to run both on `Wire` simultaneously—breaking either the `0x42` external coprocessor link or the IMU.
- **Fix:** Choose one owner for `Wire` per OpMode, or move the external ESP32-S3 coprocessor link to `UART1` (`GPIO 17/18`) so the onboard IMU stays functional.

### 3. Inverted `leftMotor` / `rightMotor` Polarity Between OpModes
- **Where:**
  - [ishant_s code.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/ishant_s%20code.cpp#L35-L36): `leftMotor` `.flipped = false` (default), `rightMotor` `.flipped = true`
  - [TeleOpAll.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp#L14-L15): `leftMotor` `.flipped = true`, `rightMotor` `.flipped = false`
  - [TestIMU.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TestIMU.cpp#L22-L23): `leftMotor` `.flipped = true`, `rightMotor` `.flipped = false`
- **Impact:** Selecting `"Robot Controller"` vs `"TeleOpAll"` on the same physical chassis reverses both drive motors (robot drives backward when pushing forward).
- **Fix:** Verify physical motor polarity on the drivetrain and standardize `.flipped` across all three OpModes.

### 4. Inverted Toggle Condition on `BTN_DPAD_RIGHT` in `ishant_s code.cpp`
- **Where:** [ishant_s code.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/ishant_s%20code.cpp#L204-L214)
- **What happened:** Pressing `BTN_DPAD_RIGHT` flips `dpadRightState ^= 1` (so initial `0` becomes `1`), yet line 214 checks `if (dpadRightState == 0)` to go to State 1—inverting the intended state machine phase relative to `dpadDownState` (`L109`).
- **Fix:** Change `L214` to `if (dpadRightState == 1)` (or use `TeleOpAll.cpp` as the base).

### 5. Non-`static` Servo Globals in `ishant_s code.cpp`
- **Where:** [ishant_s code.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/ishant_s%20code.cpp#L38-L41)
- **What happened:** `servo1`..`servo4` were declared without `static`, giving them external linkage. It currently compiles only because `TeleOpAll.cpp` marks its own `servo1`..`servo4` `static`.
- **Fix:** Mark `servo1`..`servo4` `static` in `ishant_s code.cpp` to prevent future ODR / multiple-definition linker errors.

### 6. `AutoLineFollow` (`TestIMU.cpp`) 9600-Baud Tick Dropout & `start()` Servo Init
- **Where:** [TestIMU.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TestIMU.cpp#L88-L115), [L211-L220](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TestIMU.cpp#L211-L220), and [L229-L240](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TestIMU.cpp#L229-L240)
- **What happened:**
  1. `arc8ReadPosition()` returns `false` on any 100 Hz (`10 ms`) tick where a complete ASCII integer did not finish arriving over `9600` baud UART, causing `loop()` to set `s_onLine = false` on intermediate ticks and triggering line-lost recovery prematurely if the sensor packet rate is `< 100 Hz`.
  2. `arm.begin()` and `gripper.begin()` are called in `start()` instead of `init()`, whereas the NRL contract specifies initializing hardware in `init()` so servos hold safely before match start.
  3. The file is named `TestIMU.cpp` from an earlier experiment even though the OpMode inside is `AutoLineFollow`.

### 7. CAD STL Export Units (Meters vs Millimeters)
- **Where:** [cad/](file:///home/pranab/Downloads/hypecode/cad/)
- **What happened:** 11 mechanical/aero STLs were exported in **meters** (`0.2514` instead of `251.4 mm`) and `payload.stl` (`payload (1).stl`) was exported at `0.7623` (`76.2 mm` at 1:100 scale).
- **Fix:** Always apply the slicer scale factors documented in [cad/README.md](file:///home/pranab/Downloads/hypecode/cad/README.md) before generating G-code, or re-export normalized millimeter STLs in the next CAD revision.
