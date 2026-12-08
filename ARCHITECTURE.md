# System & Firmware Architecture

This document describes how the **MostWanted (Team #285)** NRL codebase in [code/](file:///home/pranab/Downloads/hypecode/code/) is actually structured, compiled, linked, and scheduled on the **ESP32-S3** hardware.

---

## 1. Dual-MCU System Overview

The NRL platform runs a two-node wireless architecture over **ESP-NOW** (Wi-Fi peer-to-peer at 2.4 GHz, no router required), pinned to **Channel 11** for Team `#285` (`"f1"`), plus an optional external **ESP32-S3 Coprocessor** attached by Team TheF1Robotics over I2C (`0x42`):

```mermaid
flowchart LR
    subgraph CTRL["Handheld Controller (ESP32-S3)"]
        CFW["Prebuilt Firmware v1.6.0\n(controller_merged.bin)"]
        LCD["240x320 SPI TFT LCD"]
        CIMU["LSM6DSOX IMU"]
        INPUT["Sticks + 7 Buttons + 4 Bumpers/Toggles"]
    end

    subgraph ROBOT["Robot — Hexa Command Hub (ESP32-S3-DevKitC-1)"]
        NRL["libHexaNRL_static.a (SDK v1.5.0)\nNRLRunner · NRLComms · OpModeRegistry"]
        OP["Team OpModes\nTeleOpAll · RobotController · AutoLineFollow"]
        DRV["Hexa* Static Drivers\nServos · IMU · OLED · Power · LineArray · LED"]
        WIRE0["Wire (I2C0: SDA=47, SCL=48)\nOnboard IMU 0x6B"]
        WIRE1["Wire1 (I2C1: SDA=6, SCL=7)\nSH1106G OLED 0x3C"]
        ADC["SPI ADC MCP3008\nVBatt + 2x ACS712"]
        DIO["External DIO Header\nD1=35 (SDA), D3=37 (SCL)"]
    end

    subgraph COPROC["External Coprocessor (ESP32-S3 Master)"]
        EXT["Master GPIO21 (SDA) / GPIO47 (SCL)\nWrites to Slave 0x42"]
    end

    CFW <-- "ESP-NOW Ch 11\nGamepad ~100 Hz / Telemetry batched" --> NRL
    OP --> NRL
    OP --> DRV
    NRL --> WIRE1
    DRV --> WIRE0
    DRV --> ADC
    EXT -- "I2C 100 kHz (0x42)" --> DIO
```

---

## 2. How the Code is Built & Linked

### Team Identity Stamping
Team configuration lives in two places:
- [nrl-project.json](file:///home/pranab/Downloads/hypecode/code/nrl-project.json): `{ "name": "f1_updated", "teamNumber": 285, "teamName": "f1", "channel": 11, "createdYear": 2026 }`
- [platformio.ini](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/platformio.ini#L19-L27): injects `-DNRL_TEAM_NUMBER=285`, `-DNRL_WIFI_CHANNEL=11`, `-DNRL_TEAM_NAME="f1"`, `-DCONFIG_FREERTOS_HZ=1000`, `-std=gnu++17`, and USB CDC flags (`-DARDUINO_USB_MODE=1 -DARDUINO_USB_CDC_ON_BOOT=1`).

Because `libHexaNRL_static.a` is precompiled without team flags, [RobotMain.ino](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/src/RobotMain.ino#L16-L19) compiles inside the project and passes `NRL_TEAM_NUMBER`, `NRL_TEAM_NAME`, and `NRL_WIFI_CHANNEL` into `nrl_begin(...)` at boot.

### Source Discovery (`build_src_filter`)
PlatformIO is configured with `src_dir = src` and:
```ini
build_src_filter = +<**/*> +<../opmodes/**/*>
```
This compiles [RobotMain.ino](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/src/RobotMain.ino) together with **every `.cpp` file inside `RobotFirmware/opmodes/`** ([TeleOpAll.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp), [ishant_s code.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/ishant_s%20code.cpp), and [TestIMU.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TestIMU.cpp)).

### Static Libraries & `--whole-archive` Linking
The SDK ships precompiled `xtensa-esp32s3` static archives (`lib*_static.a`) across two roots:
- `RobotFirmware/lib/HexaNRL/lib/xtensa-esp32s3/libHexaNRL_static.a` (core runner, ESP-NOW comms, actions, drive/line actions, built-in example OpModes)
- `lib/Hexa*/lib/xtensa-esp32s3/libHexa*_static.a` (`HexaHAL`, `HexaIMU`, `HexaLED`, `HexaLineArray`, `HexaOLED`, `HexaPower`, `HexaServos`)

The SCons pre-script [link_prebuilt.py](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/link_prebuilt.py) performs two critical tasks:
1. **Forces `--whole-archive` on `HexaNRL`:** OpModes register themselves via C++ static constructor side effects (`REGISTER_OPMODE` / `REGISTER_OPMODE_EX` in [OpModeRegistry.h](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/lib/HexaNRL/src/OpModeRegistry.h#L49-L83)) with no direct symbol references from `setup()`. Linking `libHexaNRL_static.a` with `-Wl,--whole-archive ... -Wl,--no-whole-archive` prevents the linker from garbage-collecting self-registering objects.
2. **Fixes SCons incremental relink staleness:** Declares `env.Depends(os.path.join(env.subst("$BUILD_DIR"), "firmware.elf"), archives)` so updating any `.a` forces a relink of `firmware.elf` instead of silently flashing a stale binary.

### ABI Compatibility Guard (`NRL_ABI_VERSION`)
Because student OpModes inherit from [`NRLOpMode`](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/lib/HexaNRL/src/NRLOpMode.h#L28-L33) across the header / prebuilt `.a` boundary, `OpModeRegistrar<T>` calls `nrl_abi_v1()` (`NRL_ABI_MARKER()`). If headers and `libHexaNRL_static.a` ever get out of sync (`NRL_ABI_VERSION`), the build fails loudly at link time rather than jumping into a corrupted vtable slot on the field.

### Custom 4 MB Partition Layout
[partitions.csv](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/partitions.csv) expands `app0` to **3 MB** (`0x300000` at `0x10000`) because Arduino + FreeRTOS + ESP-NOW + Adafruit sensor dependencies exceed the default ~1.4 MB app partition:

| Name | Type | SubType | Offset | Size | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `nvs` | `data` | `nvs` | `0x9000` | `0x5000` (20 KB) | Board license (`"nrl"/"lic"`), line calibration, Wi-Fi channel, MAC pairing |
| `otadata` | `data` | `ota` | `0xe000` | `0x2000` (8 KB) | OTA boot state |
| `app0` | `app` | `ota_0` | `0x10000` | `0x300000` (3 MB) | Robot application firmware (`firmware.bin` was `842,464` bytes on Dec 7 build) |
| `spiffs` | `data` | `spiffs` | `0x310000` | `0xF0000` (960 KB) | Reserved filesystem space |

---

## 3. Boot Sequence & 100 Hz Runtime Lifecycle

1. **Pre-Serial Hardware Release ([RobotMain.ino](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/src/RobotMain.ino#L11-L20)):**
   `robotHardwareBegin()` runs **first** before `Serial.begin(115200)` and `delay(1500)`. It releases servo pins (`GPIO 39–42`, which overlap ESP32-S3 JTAG pins) and captures RTC boot diagnostics (`nrlBootCount()`, `nrlLastResetReason()`, `nrlBootloaderRetried()`).
2. **Engine Startup:**
   `nrl_begin(285, "f1", 11)` initializes ESP-NOW on channel 11, advertises all entries in `OpModeRegistry::all()` to the controller, and runs the pairing/idle UI on the `SH1106G` OLED (`Wire1`).
3. **100 Hz Deterministic Tick (`nrl_tick()`):**
   With `CONFIG_FREERTOS_HZ=1000`, `vTaskDelayUntil` achieves 1 ms timing resolution for a **100 Hz (10 ms)** control loop. Every OpMode runs for up to **2:30** (`TELEOP` or `AUTO`):

```mermaid
sequenceDiagram
    participant Runner as NRLRunner (100 Hz)
    participant GP as gamepad1 / NRLGamepad
    participant Act as NRLAction Queue (max 8)
    participant Op as Active NRLOpMode
    participant TD as TankDrive::tickAll()
    participant Tel as NRLTelemetry

    Runner->>GP: snapshot() (atomic copy from ESP-NOW Core 0)
    Runner->>Act: _advanceAction() (instant / sequential / parallel / sleep_ms)
    Runner->>Op: loop() (user control & telemetry.addData)
    Runner->>TD: tickAll() (slew-rate ramp motors toward target)
    Runner->>Tel: _autoFlush() (1 batched packet/tick, max 8 entries)
```

### Key Runtime Design Constraints
- **Action vs `loop()` Ownership ([NRLOpMode.h](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/lib/HexaNRL/src/NRLOpMode.h#L79-L89)):** Actions execute *before* `loop()` on every tick. If `loop()` unconditionally writes a motor or servo every tick, it overwrites whatever an action set. This explains why Team TheF1Robotics wrote explicit non-blocking `millis()` state machines inside `loop()` for their 3-servo arm sequences alongside manual `setPosition()` writes.
- **No `delay()` in `init()` or `loop()`:** Blocking starves ESP-NOW keepalives (`STALE_INPUT_MS`) and triggers `stateLoopOverrun()` on `botLed`.
- **Motor Ramping ([TankDrive.h](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/lib/HexaNRL/src/TankDrive.h#L47-L51)):** `TankDrive` limits per-tick output delta (`_maxDelta`, set to `0.15f` by the team) to soften reversal `dI/dt` current spikes that otherwise sag the shared battery/servo rail.
- **Paced Telemetry ([NRLTelemetry.h](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/lib/HexaNRL/src/NRLTelemetry.h#L50-L68)):** `telemetry.addData(key, val)` deduplicates unchanged values and flushes at most `BATCHES_PER_TICK = 1` ESP-NOW packet per 10 ms tick (packing up to `NRL_TELEM_BATCH_MAX = 8` keys into a single 226-byte packet across a 64-entry buffer).
