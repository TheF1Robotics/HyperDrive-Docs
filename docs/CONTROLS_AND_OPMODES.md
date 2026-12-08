# Driver Controls & OpMode Reference

Complete reference for all three OpModes compiled into the **MostWanted (Team #285)** robot firmware inside [code/RobotFirmware/opmodes/](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/).

---

## 1. Registered OpModes Overview

| File | Class Name | Controller Menu Name | Type | Last Modified | Status |
| :--- | :--- | :--- | :---: | :--- | :--- |
| [TeleOpAll.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp) | `TeleOpAll` | `"TeleOpAll"` | `TELEOP` | `2026-12-07 23:24` | Latest competition TeleOp (built into `firmware.bin`) |
| [ishant_s code.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/ishant_s%20code.cpp) | `RobotController` | `"Robot Controller"` | `TELEOP` | `2026-12-07 22:46` | Earlier TeleOp iteration by Ishant |
| [TestIMU.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TestIMU.cpp) | `AutoLineFollow` | `"AutoLineFollow"` | `AUTO` | `2026-11-16 20:22` | Early autonomous ARC8 UART1 line-follower |

> [!NOTE]
> Per [NRLGamepad.h](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/lib/HexaNRL/src/NRLGamepad.h#L20-L36), the NRL handheld controller has **7 tactile buttons + 4 shoulder/toggle inputs** and **intentionally has NO `B` button** (bit 2 is unused). `BTN_Y` is free during an active OpMode run (it acts as `BACK` only inside menus).

---

## 2. Driver Control Mapping

### `TeleOpAll` (Primary Competition TeleOp — `2026-12-07 23:24`)

| Input | Action | Details / Constants |
| :--- | :--- | :--- |
| **Left Stick Y** | Forward / Reverse | Negated (`-gamepad1.leftY()`), `0.06f` deadband, `TankDrive` ramp `0.15f` |
| **Right Stick X** | Turn Left / Right | Negated (`-gamepad1.rightX()`), `0.06f` deadband |
| **`BTN_DPAD_LEFT`** | Toggle Precision Drive | Switches `drive.setScale()` between `1.0f` (`DRIVE_SCALE_FULL`) and `0.3f` (`DRIVE_SCALE_PRECISION`) |
| **`BTN_LB`** | 3-Servo Arm Sequence Toggle | Toggles between **State 0** (stowed) and **State 1** (deployed) with `1500 ms` per-servo delay |
| **`BTN_RB`** | Servo 3 Toggle | Toggles `SERVO_3` between `160°` and `130°` (`300 ms` debounce) |
| **`BTN_DPAD_UP`** | Toggle Buzzer | Toggles `1 kHz` software-driven tone on `BUZZER_PIN` (`GPIO 21`, `500 µs` half-period) |

### `RobotController` (`ishant_s code.cpp` — `2026-12-07 22:46`)

| Input | Action | Details |
| :--- | :--- | :--- |
| **Left Stick Y / Right Stick X** | Tank Drive | `-gamepad1.leftY()`, `-gamepad1.rightX()`, ramp `0.15f` (no deadband) |
| **`BTN_RT`** | Toggle Precision Drive | `1.0f` ↔ `0.3f`; sets `userLed` solid green (`0,255,0`) or orange (`255,165,0`) |
| **`BTN_DPAD_DOWN`** | Full 3-Servo Sequence Toggle | Same State 0 ↔ State 1 collision-safe sequence (`1500 ms` steps) |
| **`BTN_DPAD_LEFT`** | Servo 3 Toggle | `160°` ↔ `130°` (`300 ms` debounce) |
| **`BTN_DPAD_UP`** | Servo 4 Manual Toggle | `170°` ↔ `70°`, **blocked** if `servo1Angle == 180.0f` for collision safety |
| **`BTN_DPAD_RIGHT`** | Servo 1/2 Sequence Toggle | Only allowed when `servo4Angle != 170.0f` (see [DEVELOPMENT_LOG.md](file:///home/pranab/Downloads/hypecode/docs/DEVELOPMENT_LOG.md) for inverted state bug) |

---

## 3. Collision-Safe 3-Servo Arm State Machine

Because the mechanical links driven by `SERVO_1`, `SERVO_2`, and `SERVO_4` physically intersect if moved out of order, the team designed a **reversible sequential state machine** with `60°/s` slew ramping (`servo.setRampRate(60.0f)`) and `1500 ms` inter-step delays:

```text
  STATE 0 (Boot / Stowed)                 STATE 1 (Deployed)
  ───────────────────────                 ──────────────────
  S4 = 170°  (70..170°)                   S4 = 70°
  S1 =   0°  (0..180°)                    S1 = 180°
  S2 = 140°  (70..140°)                   S2 = 70°

  Deploy   (0 → 1):  S4 → 70°  ──(1.5 s)──►  S1 → 180°  ──(1.5 s)──►  S2 → 70°
  Retract  (1 → 0):  S2 → 140° ──(1.5 s)──►  S1 → 0°    ──(1.5 s)──►  S4 → 170°
```

- **Servo 3 (`SERVO_3`, `130° ↔ 160°`)** operates independently as a gripper/latch toggle (`BTN_RB` in `TeleOpAll`, `BTN_DPAD_LEFT` in `RobotController`).

---

## 4. `AutoLineFollow` (`TestIMU.cpp` — `AUTO`)

Autonomous line-follower reading integer line positions (`0..7000`, center `3500`) from an **ARC8** 8-channel sensor module over `Serial1` (`9600 baud`):

- **Error & Low-Pass Filter:**
  $$e = \frac{\text{pos} - 3500}{3500}, \qquad e_{\text{filt}} \leftarrow e_{\text{filt}} + 0.40 \cdot (e - e_{\text{filt}})$$
- **Sharp Turn Mode (`|e_filt| > 0.55`):** stops forward drive (`0.0f`) and pivots at `±0.20f`.
- **PD Steering (`|e_filt| <= 0.55`):**
  $$\text{forward} = 0.17 - (0.17 - 0.05) \cdot \frac{|e_{\text{filt}}|}{0.55}, \qquad \text{turn} = \operatorname{clamp}(0.38 \cdot e_{\text{filt}} + 0.20 \cdot \Delta e_{\text{filt}}, -0.35, +0.35)$$
- **Line-Lost Recovery:** pivots toward `s_lastSeenSide` (`±0.20f`), creeps forward at `0.06f` for `200 ms` if centered, and halts `s_lineActive = false` after `900 ms` (`LINE_LOST_STOP_MS`).
- **Servos:** holds `arm` (`SERVO_4`) at `60.0f` (`ARM_UP`) and `gripper` (`SERVO_3`) at `67.0f` (`GRIP_OPEN`).

---

## 5. Controller Telemetry Keys

| OpMode | Telemetry Keys Streamed |
| :--- | :--- |
| `TeleOpAll` | `s1`, `s2`, `s3`, `s4`, `i2c`, `i2cN`, `batt`, `imu_hdg`, `imu_rdy`, `precision`, `drive_scale` |
| `RobotController` | `fwd`, `turn`, `s1`, `s2`, `s3`, `s4`, `i2c`, `i2cN`, `batt` |
| `AutoLineFollow` | `imu_hdg`, `imu_rdy`, `gyro_z`, `line_mode`, `line_on`, `line_pos`, `line_warn` |
