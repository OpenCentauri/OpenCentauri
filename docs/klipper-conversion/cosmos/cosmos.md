# COSMOS

![COSMOS logo](./assets/COSMOS_bootlogo.jpg){ width="900" }
/// caption
Credit to notgut on the OpenCentauri Discord for logo design.
///

Run Klipper on the stock mainboard.

Read the [installation instructions](./install.md).

Read about the [custom features](./features.md) offered by COSMOS.

Read about [AMS support](./ams.md) for multi-color printing.

!!! warning "**Looking for OpenCentauri patched?**"

    This is the full Klipper/Kalico firmware. For OpenCentauri patched firmware, which is based on official Elegoo firmware, see [this page](../../patched-firmware/index.md). Patched firmware was discontinued on November 25, 2026. Development now focuses on COSMOS.

!!! Danger "**Stop: Before you add any plugins**"

    The stock mainboard has extremely limited resources and very little headroom for plugins, packages, or features outside standard Klipper/Kalico. Do not attempt to install others unless you _really_ know what you are doing!

## FAQ

??? question "**What is COSMOS?**"

    Open-source firmware for the Elegoo Centauri Carbon based on Klipper/Kalico that grants full control over the hardware.


??? question "**What does COSMOS get me that the stock firmware or OC doesn't?**"

    - Enter G-code commands directly in the web interface console and calibrate from the web interface
    - View the bed mesh in the web interface
    - Display input shaper data and compare how mods affect achievable acceleration
    - Level the bed at your printing temperature to account for bed warp and improve first layers on materials such as ABS
    - Automatically load the saved `default` bed mesh, or enable adaptive meshing to probe only the area used by each print.
    - Better leveling scripts that increase accuracy
    - See fan RPM in the web interface
    - Directly set exhaust fan speed
    - Support for the CANVAS multimaterial upgrade through AFC, including automatic flashing of the CANVAS board
    - Ability to add an aftermarket AMS such as the Anycubic ACE Pro (see [AMS support](./ams.md))
    - Full control over I/O pins, which should make it possible to repurpose the part cooling fan tachometer pin for a toolhead filament detector
    - Control and dim an added toolhead LED from the web interface and printer screen
    - Dimming control on the main light
    - SSH access (user: `root`, no password by default)
    - All the major benefits of OC V3.0 (eliminating excessive outgoing traffic, homing changes to increase cable durability, fixed mid-print fan control)

??? question "**Do I need any additional hardware to run COSMOS?**"

    No, COSMOS runs entirely on the stock hardware. No additional boards or equipment are required other than a flash drive.

??? question "**How do I install COSMOS?**"

    Instructions are available [here](./install.md).

??? question "**How long does it take to install COSMOS?**"

    Installation takes <5 minutes to prepare if you already have OC installed. However, the first boot after installation takes longer than usual because new firmware is flashed to the toolhead and bed boards. This usually takes 5-10 minutes. Do not power off the printer while the startup screen says that the bed or toolhead is being flashed.

??? question "**How do I uninstall COSMOS?**"

    There is a button in the COSMOS main menu that allows you to switch the printer to OpenCentauri Patched firmware. See the [uninstall instructions](./install.md#uninstall).

??? question "**Does installing COSMOS void my printer's warranty?**"

    While we cannot say with certainty what Elegoo's position is, we have not heard reports of customers being denied warranty service or replacement parts after installing third-party firmware such as OpenCentauri.

??? question "**What do I do if I find a bug?**"

    [Open an issue on GitHub](https://github.com/OpenCentauri/cosmos/issues) and provide a brief description of what happened and the steps to reproduce it. Alternatively, drop by the #COSMOS_development channel on the [OpenCentauri Discord server](https://discord.gg/t6Cft3wNJ3) to let us know.

??? question "**Does COSMOS support the Centauri Carbon 2?**"

    Yes. COSMOS 26.10.0 adds support for Centauri 2, Centauri 2 Combo, Centauri Carbon 2, and Centauri Carbon 2 Combo. Follow the CC2 / C2 tab in the [installation instructions](./install.md).

??? question "**Will COSMOS work with the CANVAS upgrade for the Centauri Carbon 1?**"

    Yes. COSMOS drives CANVAS through AFC (see the next question), and builds and flashes Klipper firmware onto the CANVAS board for you. The four channels appear as the AFC lanes `CANVAS_1` to `CANVAS_4`, mapped to tools `T0` to `T3`, so slicers and macros address them like any other toolchanger. Enable CANVAS in `cosmos.conf` and COSMOS pulls in the matching Klipper configuration automatically. If a CANVAS toolhead is detected while the configuration is not loaded, COSMOS shuts down rather than driving hardware it is not configured for.

    Setup steps are on the [AMS support](./ams.md) page. CANVAS support is available in the `26.08.0` release and later. It is newer and less tested than the rest of COSMOS, and a few things are not implemented yet — most notably RFID spool tag reading and the CANVAS buzzer, and filament eject is disabled. Do not edit `klipper-readonly/canvas.cfg` directly; override the sections you need in `printer.cfg` instead, as updates reset it.

??? question "**What is AFC, and why does COSMOS use it for CANVAS?**"

    AFC (Automated Filament Changer) is an existing Klipper add-on for driving multimaterial units, so it already handles lanes, tool mapping, loading and unloading, runout, and LED status. COSMOS ships a [fork of AFC-Klipper-Add-On](https://github.com/suchmememanyskill/AFC-Klipper-Add-On) with the changes needed for CANVAS hardware rather than writing a CANVAS-only implementation from scratch. It is installed as part of COSMOS, so there is nothing extra to add — and, as with any other package, you should not install a different copy of it yourself.

??? question "**Is COSMOS related to the OpenCentauri board?**"

    No, the OpenCentauri board is another ongoing project to create a much more powerful drop-in mainboard replacement for the Centauri Carbon.

??? question "**Can I add a Raspberry Pi to offload work from the stock mainboard?**"

    Not currently. The stock hardware has limited processing power and memory, which is why adding a Raspberry Pi or another single-board computer may be appealing. However, the current focus is to create stable firmware for the stock board.

??? question "**How can I support COSMOS development?**"

    You can make a one-time or monthly donation to [support the OpenCentauri project on Ko-fi](https://ko-fi.com/opencentauri).

??? question "**Does COSMOS support Remote Printing or AI Detection?**"

    No, COSMOS itself does not, however through OctoEverywhere it can have both. See more here: [OctoEverywhere](./octoeverywhere.md)



![Multicolor demo print made with COSMOS and an Anycubic ACE](./assets/AMS_test.jpg){ width="500" }
/// caption
Credit to [shawn-makes-stuff](https://github.com/shawn-makes-stuff) for the multicolor demo print on a CC1 with an Anycubic ACE running COSMOS.
///
