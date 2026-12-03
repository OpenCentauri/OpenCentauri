# Custom G-code

This page contains miscellaneous information about some of the custom G-code commands obtained by reverse engineering.

## M8803

Executes the following three system commands:

- `cp /board-resource/printer.cfg /mnt/exUDISK/printer.cfg`
- `cp /board-resource/user_printer.cfg /mnt/exUDISK/user_printer.cfg`
- `cp /board-resource/unmodifiable.cfg /mnt/exUDISK/unmodifiable.cfg`

Note: exUDISK is the USB drive.

## M8807

Executes the following two system commands:

- `cp /mnt/exUDISK/printer.cfg /board-resource/printer.cfg`
- `cp /mnt/exUDISK/user_printer.cfg /board-resource/user_printer.cfg`

Note: exUDISK is the USB drive.

!!! warning
    Invalid configurations prevent the printer from booting!

!!! tip
    On [COSMOS](../klipper-conversion/cosmos/cosmos.md), Klipper configuration can be edited safely via the web interface. See [Klipper Configuration](../klipper-conversion/cosmos/features.md#klipper-configuration) for details.