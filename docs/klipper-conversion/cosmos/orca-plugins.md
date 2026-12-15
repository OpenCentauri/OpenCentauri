# OrcaSlicer Plugins

By default, OrcaSlicer's filament slots map straight to tools: `T0` always prints from whichever lane is assigned to `T0` on the printer. Two community OrcaSlicer plugins by Sims let you pick lanes as part of sending the print, so you don't have to rearrange filaments in your project or remap them in the web interface first.

These plugins work with any AFC unit, including CANVAS, Box Turtle and QuattroBox. They do not apply to the ACE Pro, because CosmoACE does not use AFC.
<div class="nowrap-first" markdown>
| Plugin Name | Description | Author | Orca Cloud | Repository | 
|---|---|---|---|---|
| Compact G-code Tools | Renumbers the tools in the G-code so they start at `T0` with no gaps. For example, a file using `T2`, `T4` and `T6` becomes `T0`, `T1` and `T2`. | Sims | [Compact G-code Tools](https://cloud.orcaslicer.com/p/388f2db0355c) | [Github](https://github.com/suchmememanyskill/orcaslicer-compact-tools) |
| AFC Tool Remap | Opens a mapping window before OrcaSlicer uploads the print, where you choose which AFC lane supplies each filament. | Sims | [AFC Tool Remap](https://cloud.orcaslicer.com/p/3d55f73d674e) | [Github](https://github.com/suchmememanyskill/orcaslicer-afc-tool-remap) |
</div>
Both plugins require OrcaSlicer 2.5.0 or later.

!!! tip "When you need Compact G-code Tools"

    CANVAS only has the tools `T0` to `T3`. If your project uses filament slots 2, 4 and 6, the G-code asks for tools the unit doesn't have. Compaction renumbers them to fit, and the remap plugin then assigns them to lanes. If you only use slots 1 to 4, AFC Tool Remap on its own is enough.

## Setup

1. Open each plugin's Orca Cloud page linked above and add it to OrcaSlicer.
1. In OrcaSlicer, open your **Process** profile and go to **Others** > **Slicing pipeline plugin**. Add Compact G-code Tools if you use it, then AFC Tool Remap. Compact G-code Tools must come **first** so the mapping window shows the final tool numbers.
1. Save the process profile.

## Using it

Slice as usual, then click **Upload** or **Upload and Print**. The mapping window shows the print preview, estimated time, filament usage, swap count, and each tool with a dropdown for choosing its lane. Lanes show their material, color and remaining weight when AFC knows them.

- **Refresh** reloads the current AFC state while preserving your lane selections where possible.
- Material mismatches appear as warnings and allow you to continue. Empty lanes and duplicate lane assignments block **Apply**.
- **Apply & Continue** updates the printer's tool mapping, verifies it, then lets OrcaSlicer continue the upload or Upload & Print action you selected.
- **Skip mapping** continues with the printer's current mapping without changing it.
- **Cancel** stops the send.

!!! note "Things to know"

    - The first time it runs, the plugin asks for network access to your printer's address. If the first load fails while that prompt is open, approve access and click **Refresh**.
    - The mapping is saved on the printer, so later prints use it too until you change it.
    - The G-code itself is not changed. Exporting to disk or sending to other printer hosts works as before.
    - Lanes only show material and color once your spools are set up in AFC. See [CANVAS and AFC troubleshooting](./troubleshooting/canvas.md) if a lane loaded before you installed COSMOS isn't showing as loaded.
