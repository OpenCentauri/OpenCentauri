# COSMOS Extra Features

This page covers COSMOS-specific features, including configuration, custom macros, and recovery options.

## Custom Macros

### CHECK_CALIBRATION

Checks whether the input shaper, default bed mesh, load cells, and extruder PID have been calibrated. If anything is missing, select `Calibrate All` in the prompt to run the complete calibration routine.

The routine uses `full_calibrate_hotend_temperature` and `full_calibrate_bed_temperature` from `cosmos.conf`; it no longer accepts temperature arguments in the macro command.

Example: `CHECK_CALIBRATION`

### BED_MESH_CALIBRATE

Heats the bed to the requested temperature, homes the printer, cleans the nozzle, calibrates the load-cell Z home, and creates a bed mesh. It also calibrates the Z offset when nozzle Z homing is disabled.

Arguments:

- `BED_TEMP`: number. Optional; defaults to the bed's current target or 60 °C.

Example: `BED_MESH_CALIBRATE BED_TEMP=60`

Run `SAVE_CONFIG` after the calibration to save the new mesh.

### LOAD_FILAMENT
Loads filament into the toolhead. After loading, a prompt asks if you want to extrude more.

Arguments:

- EXTRUDER_TEMP: number. Optional.

Example: `LOAD_FILAMENT EXTRUDER_TEMP=250`

### UNLOAD_FILAMENT
Unloads filament from the toolhead. This uses the filament cutter and keeps the extruder cold.

Example: `UNLOAD_FILAMENT`

## Klipper Configuration

COSMOS uses Klipper and lets you edit its configuration through the web interface.

Relevant files are:

- `printer.cfg`: User configuration. Add your custom Klipper macros here. SAVE_CONFIG also saves configuration to this file.
- `klipper-readonly/*.cfg`: System configuration managed by COSMOS. Do not edit these files because firmware updates reset them and discard any changes. To override a section, copy the relevant section into `printer.cfg` and edit it there.

## COSMOS settings

Edit `cosmos.conf` from the web interface to configure COSMOS. The file contains the available values and descriptions for settings including:

- the built-in screen and web UI
- update checks and the release channel
- camera and toolhead LEDs
- print heat soak, adaptive meshing, and adaptive purging
- nozzle Z homing and the end-of-print bed position
- automatic calibration temperatures

Save the file, then reboot the entire printer for changes to take effect. A Klipper firmware restart alone does not reload these settings; power cycle the printer or run `REBOOT_MACHINE`.

## Manual calibration

`CHECK_CALIBRATION` normally completes every initial calibration in one routine. Sometimes errors can prevent some printers from reaching the end of the calibration routine. If that happens, use the tabs below to run only the missing parts from the web interface's console.

Bed tramming is not part of `CHECK_CALIBRATION`. Use the `Bed tramming` tab when the bed mesh range is 0.6 mm or more, or after the bed assembly has been removed or disturbed.

The examples use the default 250 °C hotend and 60 °C bed calibration temperatures. If you changed `full_calibrate_hotend_temperature` or `full_calibrate_bed_temperature` in `cosmos.conf`, use those values instead.

=== "Input shaper"

    Remove loose objects from the bed and chamber before starting. These commands calibrate and save each axis independently:

    ``` gcode
    G28
    ACCELEROMETER_DEBUG_READ CHIP=lis2dw REG=0x0F
    SHAPER_CALIBRATE AXIS=X FORCE_SHAPER=mzv
    SAVE_CONFIG RESTART=0
    SHAPER_CALIBRATE AXIS=Y FORCE_SHAPER=mzv
    SAVE_CONFIG
    ```

    `SAVE_CONFIG RESTART=0` after the X axis preserves its successful result without intentionally restarting before the Y calibration. If X succeeds but Y fails, X remains saved and you only need to retry the Y command after the next boot. The final `SAVE_CONFIG` saves the Y result and restarts Klipper normally.

=== "Extruder PID"

    These commands move the toolhead over the purge tray, tune the extruder at the configured calibration temperature, and clean the nozzle afterward:

    ``` gcode
    MOVE_TO_TRAY
    PID_CALIBRATE HEATER=extruder TARGET=250
    CLEAN_NOZZLE
    SAVE_CONFIG
    ```

=== "Load cells"

    Clear the bed and chamber, then tare, calibrate, and save the load cells:

    ``` gcode
    G28
    LOAD_CELL_CALIBRATE TARE=TRUE SAVE=TRUE
    SAVE_CONFIG
    ```

=== "Z offset and bed mesh"

    This macro performs the load-cell Z home, Z-offset calibration when required, and the bed mesh at the chosen temperature:

    ``` gcode
    BED_MESH_CALIBRATE BED_TEMP=60
    SAVE_CONFIG
    ```

=== "Bed tramming"
 
    Tramming adjusts the four bed screws so the bed sits flat under the nozzle, leaving the bed mesh to correct only small variations. It ends by creating a new bed mesh, so run it after the other calibrations.
 
    !!! warning "The bed is hot"
 
        Tramming heats the bed, which stays hot while you adjust the screws. Take care when you remove the PEI plate and work on the bed.
 
    1. Run `MANUAL_LEVELING` from the Macros section of the web interface, or tap `Tram Bed` in the Console tab on the printer's screen. The bed heats to 60°C by default; to tram at the temperature you usually print at, set `BED_TEMP`:
 
	``` gcode
	MANUAL_LEVELING BED_TEMP=60
	```
 
    The printer homes, cleans the nozzle, heat soaks the bed for the `heatsoak` time set in `cosmos.conf`, tares the load cells, then probes next to each bed screw.
 
    1. A `Manual Leveling` prompt lists an adjustment for each screw, in this order: front right, rear right, rear left, front left. Read each adjustment like a clock face: `CW 01:20` means turn clockwise one full turn plus 20 minutes (one third of a turn). `CCW` means counter-clockwise.
    1. Remove the PEI plate to reach the screws.
    1. Turn each screw by the amount shown, working from the top while holding the bottom with a 2.5 mm hex key, as the prompt describes.
    1. Put the PEI plate back on the bed, making sure it is seated flat and aligned.
    1. Select `Retry`. The printer tares the load cells again and re-probes each screw.
    1. Repeat steps 3 to 6 until every screw shows `00:00`, or only a few minutes.
    1. Select `Done`. In the `Done Leveling` prompt, select `Bed Mesh` to probe a new mesh, then select `Save` when the `Save Configuration` prompt appears.
 
    Check the new mesh on the `Heightmap` page. A range of 0.2 mm or less is ideal.
 
After the printer restarts, run `CHECK_CALIBRATION` again. Each item should be marked `OK` before you start a print.

## Import G-code from USB

Place `.gcode` or `.gco` files in the root of a USB drive and insert it into the printer. COSMOS copies the files into its internal `gcodes` folder so they appear in the print interface. Uppercase `.GCODE` and `.GCO` extensions are also supported.

Files already present in the internal `gcodes` folder with the same name are skipped rather than overwritten.

## Recovery

=== "USB"

    COSMOS offers two recovery options through USB drives.

    ### Wi-Fi recovery: Set a Wi-Fi network via USB { #wifi-recovery-set-a-wifi-network-via-usb }

    Create a file called `wpa_supplicant.conf` in the root of your USB drive. Use the following template:

    ```
    ctrl_interface=/var/run/wpa_supplicant
    network={
        ssid="ssid"
        psk="plaintext_password"
    }
    ```

    When the USB drive is inserted, `wpa_supplicant.conf` will be deleted. Reboot your machine for the changes to take effect.

    ### Firmware recovery: Install an .swu via USB

    Copy a .swu file to the root of your USB drive and name it `emergency.swu`. When the USB drive is inserted, COSMOS renames the file to `emergency.swu.installed` and installs it. If Klipper is running, a pop-up dialog shows the installation progress. Reboot after the installation has finished.

=== "UART/FEL"

    UART/FEL is supported under COSMOS. See [the UART/FEL setup docs page](../../hardware/CC1/fel-uart-setup.md) for more information.
