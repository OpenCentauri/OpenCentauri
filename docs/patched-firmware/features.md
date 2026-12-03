# Patched Firmware Features

Features as of v0.3.0:

- SSH (user: "root", password: "OpenCentauri")
- Developer features (package manager, prevent booting Klipper, etc.)
- Boot logo can be replaced
    - [See available boot logos on GitHub](https://github.com/OpenCentauri/cc-fw-tools/tree/main/oc-patches/replace-bootlogo-patch){target="_blank"}
- Exhaust fan no longer automatically turns on during a print
    - Note: In OrcaSlicer, the default profile still turns on this fan with an M106 P3 command when printing PLA.
    - Note: For Elegoo filament profiles in OrcaSlicer, the `Exhaust fan` setting on the Cooling tab is respected. If it is enabled, the exhaust fan turns on at the specified speed.
- Homing position has been set to the front right instead of the front left, to prevent wear on the USB toolhead cable
- The web interface and integrations such as OctoEverywhere and Home Assistant now accept modifications during a print. This fixes a bug introduced in firmware 1.1.29; the fix from 1.1.42 has been backported to 1.1.40.
- The web interface's store button has been removed
- The web interface's logo has been replaced with an OpenCentauri logo
- The web interface's corner radius (white pixels near the corners) has been fixed
- Z offset can be adjusted while the printer is idle
- Files can be uploaded while the printer is printing
- Filament usage is reported via the API
- Connectivity checks are blocked (web traffic issue)
- Official OTA updates have been replaced by OpenCentauri OTA updates
- Support for USB Ethernet adapters
- New G-code commands:
    - `M8212` to turn off the chamber light
    - `M8213` to turn on the chamber light
    - `TEMPERATURE_WAIT SENSOR=box MINIMUM=XX` to wait until a certain temperature has been reached in the chamber
