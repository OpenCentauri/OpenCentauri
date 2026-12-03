# Optimized Parts

This project provides CAD models for FDM-friendly replacement parts that are as close to stock as possible. These models let CC owners print replacement parts easily and provide a base for future modifications. Most of these parts are cross-compatible with the CC2. The parts are available in the OpenCentauri CAD [GitHub repository](https://github.com/OpenCentauri/cad) in STEP, STL, and 3MF formats. The STL and 3MF files are oriented for printing.

![FDM-Optimized CC parts](./assets/optimized_parts.jpg){ width="600" }

### Parts Included { #parts-included }

Built-in support has not been added to all models where it is required. Further improvements may still be needed on some of these models. These are not fully tested designs; if you run into problems or want to contribute changes, reach out on the OpenCentauri Discord or open a pull request on the OC CAD GitHub. The following parts are included:

- Carriage part
- Extruder parts
- Front idler mounts
- Motor mounts
- Bed mounts
- Z belt tensioner
- Top rod/leadscrew mounts

Some models are not well suited to direct FDM optimization, and better community designs built from scratch are available. In particular, this applies to:

- XY bearing blocks: [clogged_nozzl3's bearing blocks](./printable_mods.md#toothed-idler-blocks) are recommended. Compatible with both toothed and standard smooth idlers.
- Toolhead cowling/shell: There are numerous toolhead cowling options that are more suitable for FDM printing, including the following:
    - [clogged_nozzl3's ACCTC cowling](https://www.printables.com/model/1575497-another-centauri-carbon-toolhead-cover): a heavily modified, low-mass Gamma variant
    - [layer.shifted's cowling](https://www.printables.com/model/1511606-centauri-carbon-lightweight-cowling): styling close to stock
    - [Robert Samples' gamma cowling](https://www.printables.com/model/1410999-g-gamma-toolhead-cover-for-elegoo-centauri-carbon): a strong, low-mass magnetic cover
    - [Synthetic Electron 3D's cowling](https://www.printables.com/model/1399340-se3d-elegoo-centauri-carbon-toolhead-cover): the first printable design, with numerous remixes

### Printing and use instructions

ABS or ASA is the minimum recommended material. Counterbore bridging eliminates the need for supports where possible. Elsewhere, built-in supports (shown in green) are included as separate objects in the printable models and are optimized for a 0.2 mm layer height. DO NOT ADD EXTRA SUPPORT. Refer to the 3MF or STL files if you are unsure of the print orientation. The Z tensioner is split into two halves that are printed separately and screwed together. You will need m3x5x4mm heatset inserts for this, as well as some m2.5 heatset inserts for the carriage. Use the style shown below rather than inserts designed for injection molding.

![Voron-style heatset insert](./assets/heatset.jpg){ width="200" }

