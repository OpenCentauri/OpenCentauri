# Install Patched Firmware

!!! warning "**Discontinuation notice**"
    Patched firmware was discontinued on **<ins>November 25, 2026</ins>**.
    Development now focuses on COSMOS, and further updates to patched firmware are not planned.

    If your printer is working and you aren't interested in updating, it is safe to
    remain on patched firmware. We recommend migrating to COSMOS for continued development and updates.

    [COSMOS installation instructions](../klipper-conversion/cosmos/install.md)

=== "Online"
    !!! warning "Online requirement"

        Your Centauri Carbon must be connected to the internet to download OpenCentauri firmware. Choose the `Local/Offline` installation method if your Centauri Carbon is not connected to the internet.

    1. [Download](https://github.com/OpenCentauri/oc-installer/releases/latest/download/oc-installer.zip) the latest OpenCentauri installer release.
    1. Insert a FAT32-formatted USB drive into your PC.
    1. Extract the `install_opencentauri` folder from `oc-installer.zip` to the root of the USB drive.
    1. Eject your USB drive from your PC and insert it into your Centauri Carbon.
    1. On your Centauri Carbon, navigate to the files tab, tap `Usb Drive`, then open the `install_opencentauri` folder.
    1. Touch and hold the `IMPORT_ME_DO_NOT_PRINT` file, then tap `Import`.
    1. In the installer, select `Install OpenCentauri` > `Install Patched (Online)`.
    1. Select `Reboot` when the installation has finished.

=== "Local/Offline"

    1. [Download](https://github.com/OpenCentauri/oc-installer/releases/latest/download/oc-installer.zip) the latest OpenCentauri installer release.
    1. Insert a FAT32-formatted USB drive into your PC.
    1. Extract the `install_opencentauri` folder from `oc-installer.zip` to the root of the USB drive.
    1. [Download update.swu](https://github.com/OpenCentauri/cc-fw-tools/releases/latest/download/update.swu) and place it inside the `install_opencentauri` folder on your USB drive.
    1. Eject your USB drive from your PC and insert it into your Centauri Carbon.
    1. On your Centauri Carbon, navigate to the files tab, tap `Usb Drive`, then open the `install_opencentauri` folder.
    1. Touch and hold the `IMPORT_ME_DO_NOT_PRINT` file, then tap `Import`.
    1. In the installer, select `Install OpenCentauri` > `Install OpenCentauri From USB`.
    1. Select `Reboot` when the installation has finished.

You should now be greeted by the OpenCentauri splash screen :tada:

This firmware works well with [modified machine start and end G-code in OrcaSlicer](./modified_start_end_machine_gcode.md), which centers the purge line and turns on the chamber light at print start. Installing this is optional but recommended.

## Update

You can either accept OTA updates directly on the device or repeat the steps in the [Installation section](#install-patched-firmware).

## Uninstall

Follow the steps again in the [Installation section](#install-patched-firmware). In the installer, select `Install Official` > `Install 1.4.46 (Online)`.
