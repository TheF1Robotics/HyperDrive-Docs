# MostWanted — Team TheF1Robotics (NRL #285)

> *"We are hardcore believers in technology—not the buzzword kind, the kind you build, wire, break at 2 AM, and rebuild better. We operate on a Mark Dowdle mindset: raw discipline, relentless endurance, and refusing to quit when the hardware fails or the clock runs down. If it needs one more iteration, we run one more iteration."*

Engineering archive for **Team TheF1Robotics** competing in the **National Robotics League (NRL)** on the **Hexa Command Hub (ESP32-S3)** platform. Hardware, 3D-printable mechanical CAD, firmware, and late-night build logs live together here—kept in sync with zero shortcuts.

---

## Team & Platform Identity

| Parameter | Value | Source |
| :--- | :--- | :--- |
| **Team / Organization** | `TheF1Robotics` (Project: `f1_updated`, Team Name: `f1`) | [nrl-project.json](file:///home/pranab/Downloads/hypecode/code/nrl-project.json) |
| **Team Number** | `285` | [platformio.ini](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/platformio.ini#L20) |
| **ESP-NOW Radio Channel** | `11` (`-DNRL_WIFI_CHANNEL=11`) | [platformio.ini](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/platformio.ini#L21) |
| **Robot MCU** | `ESP32-S3-DevKitC-1` (`240 MHz`, `4 MB` flash, `1000 Hz` FreeRTOS) | [platformio.ini](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/platformio.ini#L6-L27) |
| **HexaNRL SDK Version** | `1.5.0` (commit `db4bd4f1`) | [NRLVersion.h](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/lib/HexaNRL/src/NRLVersion.h#L13) |
| **Handheld Controller** | Prebuilt `controller_merged.bin` (`v1.6.0`) | [build-manifest.json](file:///home/pranab/Downloads/hypecode/code/ControllerFirmware/prebuilt/build-manifest.json) |
| **Actuation & Sensing** | 2× DC Drive Motors, 4× RKI-1248 Servos, LSM6DSOX IMU, MCP3008 + 2× ACS712, External ESP32-S3 I2C Slave (`0x42`), ARC8 UART1 Line Array | [BoardPins.h](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/lib/HexaNRL/src/BoardPins.h), [TeleOpAll.cpp](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp) |

---

## Repository Structure

Everything is divided cleanly into **`cad/`** (F1-inspired mechanical & 3D-printable STLs), **`code/`** (the complete PlatformIO + HexaNRL robot & controller workspace), and **`docs/`** (architecture, wiring, controls, and honest post-mortem logs):

```text
.
├── cad/                                # Mechanical & 3D-printable F1 robot STLs
│   ├── README.md                       # Part inventory, measured dimensions, slicer scaling guide
│   ├── chassis/                        # Baseplate, gear/servo base assembly, braking block, top cover
│   ├── actuation/                      # Drive/mechanism gear, servo mount, servo horns
│   ├── aero-and-bodywork/              # F1 side covers, side pipes, spoiler & spoiler holder
│   └── payload/                        # Competition payload cube model
│
├── code/                               # Complete NRL PlatformIO & Controller workspace
│   ├── README.md                       # Upstream NRL SDK v1.5.0 reference guide
│   ├── f1_updated.code-workspace       # VS Code multi-root workspace (Controller + Robot)
│   ├── nrl-project.json                # Team #285 / Channel 11 project stamp
│   ├── RobotFirmware/                  # Robot ESP32-S3 firmware project
│   │   ├── platformio.ini              # Build flags, ESP32-S3 target, lib_extra_dirs
│   │   ├── link_prebuilt.py            # Prebuilt static archive linker & dependency hook
│   │   ├── partitions.csv              # Custom 4 MB partition table (3 MB app0 + NVS)
│   │   ├── src/RobotMain.ino           # Entry point (boot + 100 Hz nrl_tick loop)
│   │   ├── opmodes/                    # Team OpModes: TeleOpAll, ishant_s code, TestIMU
│   │   └── lib/HexaNRL/                # HexaNRL runtime headers & prebuilt libHexaNRL_static.a
│   ├── ControllerFirmware/             # Prebuilt controller image (v1.6.0) & auto-flasher
│   ├── lib/                            # Precompiled Hexa* driver libraries (HAL, IMU, LED, LineArray, OLED, Power, Servos)
│   └── tools/                          # OpMode generator & Python bootstrap scripts
│
└── docs/                               # Engineering Documentation & Build Logs
    ├── ARCHITECTURE.md                 # How the real firmware is built, linked, and scheduled
    ├── BUILD_AND_FLASH.md              # Building RobotFirmware & flashing Robot/Controller safely
    ├── HARDWARE_AND_WIRING.md          # Complete GPIO map, MCP3008 power rail, I2C 0x42 bridge, UART1
    ├── CONTROLS_AND_OPMODES.md         # Driver cheat sheet, servo collision safety, AutoLineFollow PD
    └── DEVELOPMENT_LOG.md              # Chronological build log & "What Broke at 2 AM" audit
```

---

## Documentation Index

Start here depending on what you are working on:

1. **Software Architecture & Build Internals** → [ARCHITECTURE.md](file:///home/pranab/Downloads/hypecode/docs/ARCHITECTURE.md)
   Explains how `RobotMain.ino`, `link_prebuilt.py`, `--whole-archive` static linking, the `NRL_ABI_VERSION` vtable guard, ESP-NOW comms, and the 100 Hz `NRLOpMode` + `Action` scheduler actually work.
2. **Building & Flashing** → [BUILD_AND_FLASH.md](file:///home/pranab/Downloads/hypecode/docs/BUILD_AND_FLASH.md)
   PlatformIO setup, creating new OpModes, flashing the Robot ESP32-S3, and flashing the Controller while preserving the `NVS` license partition (`0x9000–0xE000`).
3. **Hardware, Pinouts & Coprocessor Wiring** → [HARDWARE_AND_WIRING.md](file:///home/pranab/Downloads/hypecode/docs/HARDWARE_AND_WIRING.md)
   Full ESP32-S3 GPIO map, ACS712/MCP3008 `5.0 V` power sensing, the custom external ESP32-S3 I2C slave (`0x42` on `D1`/`D3`), and the ARC8 `UART1` line-follower wiring.
4. **Driver Controls & OpModes** → [CONTROLS_AND_OPMODES.md](file:///home/pranab/Downloads/hypecode/docs/CONTROLS_AND_OPMODES.md)
   Button maps for [`TeleOpAll`](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TeleOpAll.cpp) and [`RobotController`](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/ishant_s%20code.cpp), collision-safe 3-servo sequencing, and [`AutoLineFollow`](file:///home/pranab/Downloads/hypecode/code/RobotFirmware/opmodes/TestIMU.cpp) PD tuning.
5. **Development Log & Known Issues** → [DEVELOPMENT_LOG.md](file:///home/pranab/Downloads/hypecode/docs/DEVELOPMENT_LOG.md)
   Reconstructed timeline from Nov 16 → Dec 7, 2026 and an honest engineering audit of every bug found in the competition code (duplicate FSM block, `Wire` bus contention, motor flip mismatch, inverted D-pad state check, and STL unit scaling).
6. **CAD & 3D Printing Guide** → [cad/README.md](file:///home/pranab/Downloads/hypecode/cad/README.md)
   Measured bounding boxes and triangle counts for all 12 STLs, slicer scaling rules (`1000×` for meters→mm on structural/aero parts, `100×` on `payload.stl`), and print orientation notes.

---

## Quick Start

### Build & Flash Robot Firmware
1. Install **VS Code** + **PlatformIO IDE**.
2. Open [f1_updated.code-workspace](file:///home/pranab/Downloads/hypecode/code/f1_updated.code-workspace) (or open `code/RobotFirmware/` directly in PlatformIO).
3. Connect the Robot ESP32-S3 via a **data** USB cable and run **PlatformIO: Upload** (or `pio run -d code/RobotFirmware -t upload`).

### Flash Handheld Controller
```bash
bash code/ControllerFirmware/flash-controller.sh
```
After flashing, open the **WiFi Channel** screen on the controller and set it to **Channel 11** to match Team `#285`.

### Slice & Print CAD Parts
Before slicing any STL in `cad/`, **verify the import scale** (see [cad/README.md](file:///home/pranab/Downloads/hypecode/cad/README.md)):
- All chassis, actuation, and bodywork STLs were exported in **meters** (`0.2514` = `251.4 mm`) → scale **1000×** (or `100,000%`) in your slicer.
- [payload.stl](file:///home/pranab/Downloads/hypecode/cad/payload/payload.stl) measures `0.7623` raw units (`3.00 in = 76.2 mm` cube) → scale **100×** (or `10,000%`) for a 76.2 mm competition payload.

---

## Ground Rules

1. **Document what broke, not just what worked.**
2. **Push clean commits with real descriptions.**
3. **Hardware and software live together—keep schematics, CAD, and code in sync.**

*Built by **TheF1Robotics**. No shortcuts.*
