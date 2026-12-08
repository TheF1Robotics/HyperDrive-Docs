# Hardware, Pinout & Coprocessor Wiring

Complete electrical and GPIO reference for the **MostWanted (Team #285)** robot on the **Hexa Command Hub (ESP32-S3)**, combining the board definitions in [BoardPins.h](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/lib/HexaNRL/src/BoardPins.h) and [RobotConfig.h](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/lib/HexaNRL/src/RobotConfig.h) with Team TheF1Robotics' custom external buses.

---

## 1. Master ESP32-S3 GPIO Map

### Drivetrain & Actuators
| Signal | Constant | GPIO | Driver Specs | Notes |
| :--- | :--- | :---: | :--- | :--- |
| Left Motor DIR | `MOTOR_L_DIR` | `5` | `HexaDCMotor` | `20 kHz` 8-bit PWM (`0–255`), `flipped = true` in `TeleOpAll` & `TestIMU`; `false` in `ishant_s code.cpp` |
| Left Motor PWM | `MOTOR_L_PWM` | `10` | `HexaDCMotor` | LEDC channel |
| Right Motor DIR | `MOTOR_R_DIR` | `11` | `HexaDCMotor` | `20 kHz` 8-bit PWM (`0–255`), `flipped = false` in `TeleOpAll` & `TestIMU`; `true` in `ishant_s code.cpp` |
| Right Motor PWM | `MOTOR_R_PWM` | `12` | `HexaDCMotor` | LEDC channel |
| Servo 1 | `SERVO_1` | `39` | `HexaServo` (RKI-1248) | `50 Hz`, 14-bit (`500–2500 µs`), `0°–180°`, start `0°`. Released from JTAG by `robotHardwareBegin()` |
| Servo 2 | `SERVO_2` | `40` | `HexaServo` (RKI-1248) | `70°–140°` software range, start `140°` |
| Servo 3 | `SERVO_3` | `41` | `HexaServo` (RKI-1248) | `130°–160°` software toggle, start `160°` |
| Servo 4 | `SERVO_4` | `42` | `HexaServo` (RKI-1248) | `70°–170°` software range, start `170°` |

### Onboard Sensors, Display & UI
| Subsystem | Constant(s) | GPIO(s) | Bus / Address | Notes |
| :--- | :--- | :---: | :--- | :--- |
| Onboard IMU (`LSM6DSOX`) | `I2C_SDA`, `I2C_SCL` | `47`, `48` | `Wire` (`I2C0`) @ `0x6B` | **Reassigned** to `0x42` slave in `ishant_s code.cpp` / `TeleOpAll.cpp` (see §3) |
| Onboard OLED (`SH1106G`) | `OLED_SDA`, `OLED_SCL` | `6`, `7` | `Wire1` (`I2C1`) @ `0x3C` | Dedicated I2C bus — unaffected when `Wire` is repurposed |
| Passive Buzzer | `BUZZER_PIN` | `21` | Digital / PWM | Toggled at `1 kHz` (`500 µs` half-period) via `BTN_DPAD_UP` in `TeleOpAll.cpp` |
| Tactile User Button | `BUTTON_PIN` | `4` | Input (active LOW) | Pairing / UI button |
| Boot Strap Button | `BOOT_PIN` | `0` | Input (active LOW) | Download mode strap |
| NeoPixel Status Strip | `LED_STATUS_PIN` | `38` | WS2812B (2 pixels) | Pixel `0` = `botLed` (framework), Pixel `1` = `userLed` (team code) |

### Power & Current Sensing (`MCP3008` 10-bit SPI ADC)
From [HexaPower.h](file:///home/pranab/Downloads/hypecode/code/lib/HexaPower/src/HexaPower.h):
- **Dedicated SPI Bus (`1 MHz`):** `MCP3008_CS = 8`, `MCP3008_SCK = 14`, `MCP3008_MISO = 9`, `MCP3008_MOSI = 13`.
- **ADC Reference:** `VREF = 5.0 V` (**not** `3.3 V`).

| MCP3008 Channel | Signal | Formula / Calibration Default |
| :---: | :--- | :--- |
| `CH0` | Battery pack voltage divider | `vbattScale = 2.468f`, low-battery threshold `10.5 V` (3S LiPo) |
| `CH1` | `ACS712 #1` — **Main / total** battery current | `acsSensitivity = 0.100 V/A`, EMA `alpha = 0.25f` |
| `CH2` | `ACS712 #2` — **DC-motor** branch current | Measures motor rail branch |
| Derived (`CH1 − CH2`) | **Servo rail** current | No dedicated servo current sensor on PCB; computed as `main − motor` |
| `CH3`–`CH7` | `ADC_EXT_1` … `ADC_EXT_5` | External 0–5 V analog breakout connectors |

> [!NOTE]
> Per [HexaServo.h](file:///home/pranab/Downloads/hypecode/code/lib/HexaServos/src/HexaServo.h#L54-L57), **servos share the battery rail with no dedicated BEC/regulator**. Holding torque under load can cause audible buzzing on battery power; `TankDrive::setRampRate(0.15f)` helps damp motor reversal `dI/dt` spikes that couple into the servo rail.

---

## 2. External Digital & UART Breakouts

| Header / Name | Constant | GPIO | Team / SDK Usage |
| :--- | :--- | :---: | :--- |
| J14 Pin 2 | `DIGITAL_D1` / `DIGITAL_5` | `35` | **External I2C Slave SDA (`0x42`)** in `TeleOpAll.cpp` & `ishant_s code.cpp` |
| J15 Pin 2 | `DIGITAL_D2` / `DIGITAL_6` | `36` | Spare digital I/O |
| J16 Pin 2 | `DIGITAL_D3` / `DIGITAL_7` | `37` | **External I2C Slave SCL (`0x42`)** in `TeleOpAll.cpp` & `ishant_s code.cpp` |
| UART1 TX | `UART1_TX` / `LINE_SIG` | `17` | **ARC8 line sensor UART1** in `TestIMU.cpp` (shares pin with IR mux `LINE_SIG`) |
| UART1 RX | `UART1_RX` / `LINE_SEL_0` | `18` | **ARC8 line sensor UART1** in `TestIMU.cpp` (shares pin with IR mux `LINE_SEL_0`) |
| J21 / J22 | `DIGITAL_1`..`4` | `1, 2, 15, 16` | General GPIO / bench-only Motor 3 & 4 / `LINE_SEL_1` (`15`) & `LINE_SEL_2` (`16`) |

---

## 3. Team Custom Subsystem Wiring

### A. External ESP32-S3 Coprocessor over I2C (`0x42`)
Both [ishant_s code.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/ishant_s%20code.cpp#L6-L11) and [TeleOpAll.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp#L192-L196) configure the Robot Command Hub as an **I2C Slave at address `0x42` (`100 kHz`)**:

```text
External ESP32-S3 (I2C Master)          Hexa Command Hub (I2C Slave @ 0x42)
──────────────────────────────          ───────────────────────────────────
  GPIO21 (SDA) ───────────────────────► DIGITAL_D1 / J14 (GPIO35)
  GPIO47 (SCL) ───────────────────────► DIGITAL_D3 / J16 (GPIO37)
  GND          ───────────────────────► GND
```

- Incoming 32-byte ASCII payloads are captured inside `onI2CReceive()` under a FreeRTOS spinlock (`portMUX_TYPE i2cMux`) and forwarded to controller telemetry under keys `"i2c"` and `"i2cN"`.
- **Important Bus Conflict:** Reconfiguring `Wire` as a slave on `GPIO35/37` replaces the onboard LSM6DSOX IMU's `Wire` master bus (`GPIO47/48`). The `Wire` ESP log tag is silenced via `esp_log_level_set("Wire", ESP_LOG_NONE)` so background 100 Hz IMU polling does not flood the serial monitor with `"Bus is in Slave Mode"`. (`Wire1` for the OLED stays untouched.)

### B. ARC8 Line Array over UART1 (`TestIMU.cpp`)
In [TestIMU.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TestIMU.cpp#L8-L11), an external **ARC8** muxed line-follower module is wired to `Serial1` (`9600 baud`, `8N1`):
- **4-pin JST → UART port:** `RX1` (`GPIO18`), `TX1` (`GPIO17`), `3.3V`, `GND`
- **2-pin JST → Digital port:** `D4`, `D5` (module power/control)
