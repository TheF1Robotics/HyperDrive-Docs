# Build, Tooling & Flashing Guide

Step-by-step instructions for compiling the **Team TheF1Robotics (`#285`)** robot firmware, scaffolding new OpModes, and safely flashing both the Robot and Controller ESP32-S3 boards.

---

## 1. Prerequisites

| Tool | Purpose | Notes |
| :--- | :--- | :--- |
| **[VS Code](https://code.visualstudio.com/)** | IDE | Open [f1_updated.code-workspace](file:///home/pranab/Downloads/hypecode/code/f1_updated.code-workspace) |
| **[PlatformIO IDE](https://platformio.org/install/ide?install=vscode)** | ESP32-S3 compiler & uploader | Installs `espressif32@^6.4.0` + `Adafruit NeoPixel`, `Adafruit LSM6DS`, `Adafruit Unified Sensor` automatically |
| **Python 3.7+** | OpMode wizard & controller flasher | Auto-installed via `code/tools/ensure-python.sh` / `.ps1` if missing |
| **USB Data Cable** | Flashing ESP32-S3 | Must be a **data** cable (not charge-only), plugged directly into laptop |

---

## 2. Building & Uploading Robot Firmware

### Via VS Code + PlatformIO
1. Open [code/f1_updated.code-workspace](file:///home/pranab/Downloads/hypecode/code/f1_updated.code-workspace) in VS Code.
2. Connect the **Robot (Hexa Command Hub)** ESP32-S3 via USB.
3. Run **PlatformIO: Build** (`Ctrl+Alt+B`) or **PlatformIO: Upload** (`Ctrl+Alt+U`) targeting the `RobotFirmware` folder (`[env:robot]`).

### Via PlatformIO CLI
```bash
# Build only
pio run -d code/RobotFirmware

# Build and upload to Robot ESP32-S3
pio run -d code/RobotFirmware -t upload

# Open 115200 baud USB CDC serial monitor
pio device monitor -d code/RobotFirmware -b 115200
```

> [!NOTE]
> Verify team flags in [platformio.ini](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/platformio.ini#L19-L22):
> `-DNRL_TEAM_NUMBER=285`, `-DNRL_WIFI_CHANNEL=11`, `-DNRL_TEAM_NAME="f1"`.
> If competing on a field assigned to Channel `1` or `6`, update `-DNRL_WIFI_CHANNEL` and match the controller's **WiFi Channel** screen.

---

## 3. Creating a New OpMode

PlatformIO automatically compiles every `.cpp` file placed in [code/RobotFirmware/opmodes/](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/).

Use the NRL OpMode generator so the `REGISTER_OPMODE(...)` macro and lifecycle skeleton are stamped properly:
- **VS Code Task:** `Ctrl+Shift+P` → `Tasks: Run Task` → **`NRL: New OpMode`**
- **Linux / macOS:**
  ```bash
  bash code/tools/new-nrl-opmode.sh
  ```
- **Windows:** Double-click `code\tools\new-nrl-opmode.bat`
- **Non-interactive CLI:**
  ```bash
  python3 code/tools/nrl_new_opmode.py --name MyAuto --type auto --display "My Auto" --yes
  ```

> [!IMPORTANT]
> **Avoid global symbol collisions across OpModes:** Because `build_src_filter` links all `opmodes/*.cpp` files into a single firmware binary, mark file-scope hardware objects (`leftMotor`, `rightMotor`, `servo1..4`, `imu`, `drive`), helper functions, and state variables `static` (or place them inside an anonymous namespace).

---

## 4. Flashing the Handheld Controller (Prebuilt)

The controller runs prebuilt firmware (`v1.6.0` in [code/ControllerFirmware/prebuilt/controller_merged.bin](file:///home/pranab/Downloads/hypecode/code/ControllerFirmware/prebuilt/controller_merged.bin)) and is never compiled locally.

- **Linux / macOS:**
  ```bash
  bash code/ControllerFirmware/flash-controller.sh
  ```
- **Windows:** Double-click `code\ControllerFirmware\flash-controller.bat`
- **VS Code Task:** `Ctrl+Shift+P` → `Tasks: Run Task` → **`NRL: Flash Controller`**
- **Explicit port override:**
  ```bash
  python3 code/ControllerFirmware/flash_controller.py --port /dev/ttyUSB0 --baud 115200
  ```

### Why `flash_controller.py` Skips `0x9000–0xE000` (NVS Protection)
Do **not** flash `controller_merged.bin` manually with a raw `esptool.py write_flash 0x0 ...` command! As documented in [flash_controller.py](file:///home/pranab/Downloads/hypecode/code/ControllerFirmware/flash_controller.py#L33-L49):
- `0x9000–0xE000` is the `nvs` partition (`20 KB`).
- On the controller, `nvs` stores the paired robot MAC and Wi-Fi channel.
- If a **Robot** board is accidentally plugged in during a raw `0x0` flash, wiping `nvs` erases the board's provisioned license (`namespace "nrl", key "lic"`), causing the robot to boot dark (`ST:E27` on serial) until re-provisioned by the NRL Flash Station.
- `flash_controller.py` splits the merged image around `NVS_START = 0x9000` and `NVS_END = 0xE000` (after verifying that window contains only `0xFF` padding) and filters USB bridge VIDs (`0x10C4` CP210x, `0x1A86` CH340, `0x0403` FTDI, `0x303A` Espressif USB) so phantom Intel AMT/SOL COM ports are ignored.

After flashing, open the **WiFi Channel** screen on the controller and select **Channel 11**.

---

## 5. Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `UnknownPlatform ... espressif32 ... version=None` | Corrupted local PlatformIO `espressif32` package | Run `pio platform uninstall espressif32 && pio platform install espressif32` (or delete `~/.platformio/platforms/espressif32`) |
| `Failed to connect to ESP32-S3: No serial data received` | Charge-only cable, missing USB-UART driver, or auto-reset failure | Use a direct data USB cable, install Silicon Labs **CP210x** drivers, or run `flash_controller.py --manual-download` (hold `BOOT`, tap `RESET`, release `BOOT`) |
| `undefined reference to nrl_abi_v1()` | Header / `libHexaNRL_static.a` version mismatch | Ensure `NRLOpMode.h` (`NRL_ABI_VERSION`) matches the shipped `libHexaNRL_static.a` |
| Serial monitor silent after boot | USB CDC enumeration or missing monitor speed | Set `monitor_speed = 115200` and wait ~1.5 s after reset (`RobotMain.ino` delays `1500 ms` for CDC enumeration) |
