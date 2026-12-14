# CC2 / C2 update archive

## Updating locally (via USB)

1. Download a firmware package from the [Firmware update archive](#firmware-update-archive) section.
2. Plug in a USB thumb drive and place the downloaded file in the root directory of the USB drive.
    - You do not need to decrypt/unpack this update. Place the `.zip.sig` file on the USB drive.
3. Plug the USB thumb drive into your printer.
4. Navigate to Settings, `Check for Updates`, `Offline Update`, and select the downloaded update.

![Local firmware update screen](../assets/localupdate2.jpg){ width="400" }
/// caption
Credit to foggingweeb on the OpenCentauri Discord.
///

## Decrypting & Unpacking updates

*Note: This is for firmware research only*

The Centauri Carbon 2 and Centauri 2 deliver updates in a `.zip.sig` format. The `.sig` layer appears to be an encryption and metadata wrapper. The ZIP archive contains two files:

- `*.swu.sig`: The update package.
- `*.json.sig`: Metadata information (such as version details) about other files in the ZIP archive.

??? "Online Firmware unpacker"
    <iframe src="/extras/cc2_update_decrypt.html" width="100%" height="500"></iframe>

![update contents](../assets/swu2.png){ width="400" }
/// caption
Credit to Sims on the OpenCentauri Discord.
///

The Centauri Carbon 2 employs an A/B partition scheme managed by `swupdate`. Updates are written to the inactive slot, which then becomes the primary boot partition upon the next restart.

## Firmware update archive

=== "CC2 (Centauri Carbon 2)"

    !!! note "Centauri Carbon 2 (CC2) firmware only"
        The updates below are specifically for the **Centauri Carbon 2 (CC2)**. Only install them on that machine type.

    ??? warning "SSH disabled from v02.00.02.00 onwards"
        CC2 firmware v02.00.02.00 and later omits the SSH service, making it harder to inspect a running printer.

    ??? warning "Downgrades disabled from v02.00.02.00 onwards"
        CC2 firmware v02.00.02.00 and later blocks downgrades to any version older than the one currently installed. To downgrade to v01.03.02.51, use the repacked firmware linked below at your own risk.

        [Download repacked v01.03.02.51](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2_eeb001_99.99.99.99_from51.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    ### v02.02.00.03 (Released 10/12/2026)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-02.02.00.03-11c1afebb4c37a482202e16eec405b48-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:

    1. Added print progress and remaining time to the printing screen.
    2. Added total layer count and file creation time to print information.

    ### v02.01.01.13 (Released 06/11/2026)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-02.01.01.13-01281254ec29edffa20766ec3ba279d4-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:
    
    1. Fixed known issues.
    1. Fixed UI issues

    ### v02.01.01.07 (Released 10/10/2026)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-02.01.01.07-1cbee81a985601d1944cea50773793ba-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:

    1. Added print progress and remaining time to the printing screen.
    1. Added total layer count and file creation time to print information.
    1. Fixed account avatar display issues in certain scenarios.
    1. Fixed an intermittent issue where the app showed no thumbnail when starting a print from a USB drive.
    1. Fixed intermittent Wi-Fi connection issues.
    1. Fixed UI and text display issues in certain scenarios.
    1. Fixed several other known issues.

    ### v02.01.00.00 (Released 08/07/2026)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-02.01.00.00-0ba7e15363653ade503eff80d9d3493a-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:

    1. Adjusted the interaction mechanism between the device and the cloud when WAN access fails in certain scenarios.
    1. Fixed the issue of duplicate uploads of WAN printing history records.
    1. Optimized error prompts displayed when the device enters certain abnormal states.
    1. Optimized the feed and retract status changes of the extruder during print pause.
    1. Resolved several known bugs to improve overall device operating stability.
    1. Improved parts of the UI.

    ### v02.00.02.00 (Released 28/05/2026)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-02.00.02.00-a3a76f4eb7036027e0927d7f9184a092-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:

    1. Implemented several UI adjustments.
    1. Added a weak-signal reminder for Wi-Fi connections.
    1. Fixed occasional Error 803 triggered by heating commands.
    1. Fixed the occasional mismatch between time-lapse video filenames and print filenames during export.
    1. Fixed the issue where resume printing failed after power loss when using an external spool under certain conditions.

    ### v01.03.02.51 (Released 09/05/2026)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-01.03.02.51-2ab3ffd72854dfd40af180c57fb9bb31-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:

    1. Added the ability to exclude and reset regions containing foreign objects.
    1. Enhanced handling of LAN file upload errors.
    1. Fixed display issues in the UI.
    1. Fixed an issue where a 1252 error would cause pop-up dialogs to get stuck, even when the system was idle.
    1. Fixed a bug where print history showed a total print time of 0 after resuming printing following a power outage.

    ### v01.03.02.36 (Released 09/04/2026)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-01.03.02.36-ee76546c665bb272b43798813f60f8dd-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:

    1. Improved stability during device network connection and account binding.
    1. Updated built-in filament parameters.
    1. Optimized print recovery quality after pause/resume.
    1. Enhanced error dialog logic for better user experience.
    1. Improved file switching smoothness when using USB drives.
    1. Fixed occasional 803 error that occurred in certain usage scenarios.
    1. Resolved intermittent "Printer Busy" issue after file upload.

    ### v01.03.01.89 (Released 09/01/2026)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-01.03.01.89-18d82e89afe354a5801102751e838fcb-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:

    1. Added ELEGOO Matrix APP binding function (APP requires v1.0.11 or later)
    2. Added ElegooSlicer binding function (requires v1.3.0.11 or later)
    3. Optimized occasional screen flickering during LAN video streaming
    4. Optimized filament breakage handling during multi-color printing
    5. Enhanced CANVAS plug/unplug handling during printing
    6. Fixed abnormal settings and reset issues in filament selection
    7. Fixed occasional Wi-Fi disconnections

    ### v01.01.16.64 (Released 11/12/2025)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-01.01.16.64-0e8e05b1a71e193e1cf428db7280c664-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:

    1. Optimized the process of material feeding and unloading
    2. Optimized the flushing process during material change
    3. Adjusted the material exhaustion handling process in multi-color mode
    4. Added material breakage alarm function
    5. Added screen off after 25 minutes option
    6. Fixed the issue with abnormal cavity temperature alarm
    7. Fixed the problem of incomplete material display
    8. Improved connection stability with slicing software

    ### v01.01.16.40 (Released 17/11/2025)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-01.01.16.40-3b88c664cbd7e5a29bcd44868321971d-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:

    1. Optimized the retry mechanism for feeding failures under CANVAS
    2. Fixed the issue where the tool head consumable detection failed to trigger under certain conditions
    3. Resolved the abnormal triggering count issue of filament entanglement detection
    4. Fixed the abnormal display issue during Wi-Fi search
    5. Adjusted the RFID recognition status to avoid detection during self-check
    6. Fixed the file display abnormality issue
    7. Added multilingual display support

    ### v01.01.16.21 (Released 31/10/2025)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/cc2-01.01.16.21-a20c212081d7287869bf094cb1522106-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

=== "C2 (Centauri 2)"

    !!! note "Centauri 2 (C2) firmware only"
        The updates below are specifically for the **Centauri 2 (C2)**. Only install them on that machine type.

    ### v02.01.01.04 (Released 31/08/2026)
    [Download](https://github.com/suchmememanyskill/cc2-firmwares/raw/refs/heads/main/c2-02.01.01.04-23407a24dd2a962fcde40e6503544cae-release-abroad.zip.sig){  referrerpolicy="no-referrer" .md-button .md-button--primary }

    Changelog:

    1. Improved UI display in certain interfaces.
    1. Fixed several localization display issues.
    1. Fixed an occasional issue where the filament type could be displayed incorrectly.
    1. Fixed a rare issue where printing could continue without filament being extruded.
    1. Added an alert for screen mismatch.
    1. Added support for one-tap printing via the ELEGOO Matrix App. Requires app version 1.2.5 or later.
