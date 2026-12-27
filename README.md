# SnapScreen

## Your printer. Your workspace. One dedicated touchscreen.

**A free ESP32-P4 touchscreen workstation for Snapmaker U1.**

## SnapScreen XL 1.2.0

**Hardware testing is pending.** Both P4 builds passed local checks. This release has not been tested on physical panels.

On an idle SnapScreen XL panel, open **Settings → Check for updates** and confirm **1.2.0** after restart. Existing installations can update without USB. This release does not update the C6.

| Use case | Downloads |
| --- | --- |
| First setup on Windows | [Windows x64, both P4 families](https://github.com/AlphaStudioDE/SnapScreen/releases/download/SnapScreen_1.2.0_firmware/SnapScreen-XL-Windows-x64-1.2.0-Dual-P4.zip) |
| First setup on macOS | [Apple Silicon](https://github.com/AlphaStudioDE/SnapScreen/releases/download/SnapScreen_1.2.0_firmware/XL-macOS-arm64-1.0.11.zip) · [Intel](https://github.com/AlphaStudioDE/SnapScreen/releases/download/SnapScreen_1.2.0_firmware/XL-macOS-x86_64-1.0.11.zip) |
| SD update for an installed XL panel | [P4 v1](https://github.com/AlphaStudioDE/SnapScreen/releases/download/SnapScreen_1.2.0_firmware/SnapScreen-XL-1.2.0-P4-v1-SD.zip) · [P4 v3](https://github.com/AlphaStudioDE/SnapScreen/releases/download/SnapScreen_1.2.0_firmware/SnapScreen-XL-1.2.0-P4-v3-SD.zip) |
| Verification and feedback | [SHA-256 checksums](https://github.com/AlphaStudioDE/SnapScreen/releases/download/SnapScreen_1.2.0_firmware/SHA256SUMS.txt) · [Tester checklist](https://github.com/AlphaStudioDE/SnapScreen/releases/download/SnapScreen_1.2.0_firmware/SnapScreen-1.2.0-Tester-Checklist-EN.txt) |

For a first installation, extract the complete ZIP. SnapScreen is free and uses the four native U1 spool positions. Select **SnapScreen** in the installer. Choose **Network** for the current firmware. The Windows ZIP also includes the offline SD files. Both macOS network launchers retain version 1.0.11 and are not notarized by Apple.

[Release notes](https://github.com/AlphaStudioDE/SnapScreen/releases/tag/SnapScreen_1.2.0_firmware) · [Tester downloads](https://github.com/AlphaStudioDE/SnapScreen/releases/tag/SnapScreen_Tester_Installer) · [Previous release](https://github.com/AlphaStudioDE/SnapScreen/releases/tag/SnapScreen_1.1.2_firmware)

### What changed

- The Filaments console verifies the current step before applying Continue, Finish or Cancel. A timeout cannot cancel a different operation on the same head.
- Loading and unloading recheck the selected inlet. When a file has no palette, the preview uses the four U1 positions and marks missing colors in gray.
- If Klipper restarts, the panel discards pending commands and waits for fresh printer data.
- The panel rechecks the print session before starting a file. It also checks for filament operations before a print or update.
- Preview colors keep their tool positions, including repeated colors and empty entries. The G-code palette takes priority.

[Panel build guide in English](docs/BUILD-GUIDE-EN.md) · [Instrukcja budowy po polsku](docs/BUILD-GUIDE-PL.md)

SnapScreen brings configurable dashboards, printer controls, file browsing,
G-code previews, camera viewing, macros and diagnostics to a dedicated
ESP32-P4 touchscreen beside your printer. It runs on the panel itself; a
Raspberry Pi is not required to host the touchscreen application.

SnapScreen is independent software. “KlipperScreen on steroids” describes the
idea, not an official association with or a renamed copy of KlipperScreen.

**SnapScreen is free to use. No activation payment, order or personal ticket is
required.** Builders supply their own hardware. Free distribution does not imply
an open-source licence; no firmware source is published in this repository.

### See SnapScreen on the panel

These are **actual 1024 × 600 screenshots from the ESP32-P4 panel**, using
**Satin Ribbon / Blue / dark** in the local **1.0.10 interface preview**.
[Browse all 29 workspaces and views](docs/SCREENSHOT-GALLERY.md) ·
[Feature-to-screenshot map](docs/FEATURE-MAP-EN.md) ·
[Contest project overview](docs/CONTEST-SUBMISSION-EN.md)

![SnapScreen print monitor with four native tools and embedded preview](images/screenshots/satin-blue/printing.png)

The print monitor combines native tool/material colors, the active filament path,
a 2D/3D preview, progress, ETA, layers, temperatures, speed and flow.

| Native filament management | A configurable home dashboard |
|---|---|
| ![Four native tools and the selected filament console](images/screenshots/satin-blue/filaments.png) | ![Four hotends, printer state, progress and connectivity](images/screenshots/satin-blue/status.png) |
| Materials, colors and load/unload workflow entry for the printer's own tools. | Combine readings and progress around your own workflow. |

| Widget library | Touch-and-hold editing |
|---|---|
| ![Widget library with categories and previews](images/screenshots/satin-blue/widget-library.png) | ![Dashboard editor with selected widget and edit controls](images/screenshots/satin-blue/editor.png) |
| Preview widgets and choose supported sizes and presentations. | Arrange the workspace and keep saved layouts. |

| G-code inspection | Bed-surface inspection |
|---|---|
| ![Loaded G-code with feature filters](images/screenshots/satin-blue/preview-filters.png) | ![Three-dimensional mesh and height statistics](images/screenshots/satin-blue/leveling-toggle.png) |
| Inspect the toolpath, model details, visibility, pan/rotate/zoom and lighting. | Inspect the available mesh in 2D/3D without starting a calibration. |

| Thermal workspace | Motion workspace |
|---|---|
| ![Four-hotend chart, cooling and tool controls](images/screenshots/satin-blue/temperatures-left.png) | ![XYZ jog, steps, coordinates and homing controls](images/screenshots/satin-blue/movement.png) |
| Hotend history, tool selection, readiness, cooling and overrides. | Reach ordinary movement controls when printer state permits. |

| Printer macros |
|---|
| ![Printer-provided macro library and console](images/screenshots/satin-blue/macros.png) |
| Discover printer-provided shortcuts and keep the console beside them. |

The interface was captured on hardware with **illustrative telemetry from an
isolated presentation source**. The images are not proof of a physical print,
heating, motion, filament loading or calibration test. Printer-specific features
depend on API/configuration. No printer commands were invoked by capture automation.

The screenshots above show the earlier 1.0.10 interface. Use the links at the top for the current application.

### More of your workflow, right beside the printer

| Feature | What it brings to your workspace |
|---|---|
| Configurable dashboards | Arrange temperature, status and print-progress widgets around your workflow. |
| Printer controls and macros | Reach normal printer actions, native tool selection and workshop shortcuts from the touchscreen. |
| Files and previews | Browse jobs and inspect supported 2D/3D G-code previews. |
| Camera and monitoring | Follow the printer view and live information when provided by the printer. |
| Workshop tools | Access the terminal, bed-mesh view and diagnostics. |
| Themes and layout editing | Shape the screen around your setup; touch and hold to add widgets. |

Feature availability depends on the printer API and configuration.

### SnapScreen and PrismFlow

This repository is dedicated to the **free printer panel**. Filament changer
integration belongs to [PrismFlow](https://github.com/AlphaStudioDE/PrismFlow),
which retains its existing activation system. Changer controls in SnapScreen
are grey and inactive; selecting them explains the PrismFlow requirement.
Normal printer-native tool selection remains available.

The panel-only build does not require CFS units, CAN modules, PTFE splitters,
rewinders, bearings or a 24 V changer power supply. It does not require flashing
a modified C6 CAN bridge.

### Hardware and installation

The current XL hardware is the supported GUITION JC1060P470 M3/ETH display and
carrier combination: 7-inch 1024 × 600 capacitive touch, ESP32-P4 with C6 companion,
16 MiB flash and 32 MiB PSRAM. Older P4 and P4 v3.2 require different images.
The dual-P4 USB helper detects CPU revision and chooses the matching firmware;
CPU detection does not identify every possible LCD panel variant.

Use the complete matching installer and its guide. Never bypass revision or
partition checks with `--force`, erase a board to bypass a refusal, or use another
board's backup. Keep the helper's private full backup locally.

### Public downloads and compatibility

[Browse public releases](https://github.com/AlphaStudioDE/SnapScreen/releases/latest).
Free firmware uses **`snapscreen-free.ssota`** for older P4 and
**`snapscreen-free-p4v3.ssota`** for the new P4 family. These files are signed
application packages, not raw USB boot images. Do not flash them at guessed offsets.

For updates, use the product and P4 family already installed on your panel. The free Windows kit includes the original 1.0.8 setup wizard with the new 1.2.0 application packages. The [archived contest kit](https://github.com/AlphaStudioDE/SnapScreen/releases/tag/SnapScreen_1.0.8_firmware) remains available for reference.

Some older firmware downloads from this address predate the split between the two products. The `firmwarexl*.ssota` compatibility files belong to PrismFlow and require activation. SnapScreen itself uses the two free packages listed above.

The basic USB-powered panel requires no soldering. A suitable regulated 5 V
supply and USB data cable are needed; use the exact carrier manual for connectors.
The final enclosure STL and exact fastener specification are separate mechanical
deliverables and are not included. Builders purchase their own hardware.

Both projects communicate with the printer over its local API. The contest
demonstration targets Snapmaker U1. Compatibility with other Klipper/Moonraker
printers requires separate verification. Do not expose printer control APIs to
the Internet for this setup.

### Community and feedback

Report the product version, P4 revision, board/panel model and the exact observed
behavior. Do not attach private full-flash backups, Wi-Fi credentials or personal
activation tickets to public issues.

Created by Damian Borkowski / PrismFlow.

