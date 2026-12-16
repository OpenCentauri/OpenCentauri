# CANVAS and AFC

## The print pauses after the purge, or reports the hub is not clear

```
CANVAS_1 Hub not clear when trying to load.
Please check that hub does not contain broken filament and is clear
```

Migrating to COSMOS does not carry CANVAS state across, so filament that is physically loaded is invisible to AFC. Heat the extruder from the web interface, run the unload filament macro until the toolhead is definitely clear, then set your lanes up in the web interface. Alternatively, force the lane's state with `SET_LANE_LOADED LANE=CANVAS_1`, substituting the lane you actually have loaded.

`BT_TOOL_UNLOAD` and `BT_MOVE` will not help here, because as far as AFC is concerned, no lane is loaded.

## The print comes out in the wrong colors { #the-print-comes-out-in-the-wrong-colours }

OrcaSlicer sends tool numbers, not colors. `T0` prints from whichever lane is mapped to `T0` on the printer, which may not be the spool you picked in Orca. You can fix the mapping in three ways:

- Install the [AFC Tool Remap plugin](../orca-plugins.md) and choose lanes in OrcaSlicer when you send the print.
- Upload from OrcaSlicer, then **start** the print from the web interface. The mapping menu is there.
- Use OrcaSlicer's sync filaments button so the project matches what's loaded. Syncing only works once the spools are added in AFC; otherwise, there is nothing to map to.

## "Front cover has fallen off" on a printer without a CANVAS

The cover sensor is part of the CANVAS configuration, so enabling AFC for another unit such as a Box Turtle brings it along. Disable it in `printer.cfg`:

```
[!gcode_button toolhead_front_cover_detection]
```
