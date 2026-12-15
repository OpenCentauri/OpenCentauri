# Addons

COSMOS can install a small set of community Klipper add-ons with the `addons` command. Each one is downloaded from its own GitHub repository into the printer's Klipper plugins folder.

!!! danger "Addons are not developed by the OpenCentauri team"

    Each addon lives in its own repository outside COSMOS. Review an addon's repository before installing it. The stock mainboard has very little spare memory, so only install what you actually need.

## Available addons
<div class="nowrap-first" markdown>
| Addon Name | Description | Author | Repository
|---|---|---|---|
| `dragonbreath` | Klipper integration for the custom DragonBreath firmware for the Biqu Panda Breath. | plastikman | [plastikman/dragonbreath-klipper](https://github.com/plastikman/dragonbreath-klipper) | 
| `knock-macros` | Knock a rhythm on the printer frame to run a macro. | shawn-makes-stuff | [shawn-makes-stuff/Klipper-Knock-Macros](https://github.com/shawn-makes-stuff/Klipper-Knock-Macros) | 
| `led-effect` | LED effects plugin for Klipper. | julianschill | [julianschill/klipper-led_effect](https://github.com/julianschill/klipper-led_effect)
|`tap_recorder` | Adds a `[tap_recorder]` module that can record tap data.   | jamessturton |[jamesturton/klipper-tap-recorder](https://github.com/jamesturton/klipper-tap-recorder) |
</div>
## Managing addons

Connect to the printer over SSH to run these commands. The printer needs an internet connection to download addons. Run `addons -h` to see the available commands.

=== "List"

    Shows every available addon, its repository, and whether it is installed:

    ```
    addons list
    ```

=== "Install"

    ```
    addons install led-effect
    ```

    The command shows the addon's repository and asks you to type `continue` to confirm. After installing, it prints a link to the addon's README and restarts Moonraker and Klipper.

    Most addons do nothing until you configure them. Follow the addon's README and add its configuration to `printer.cfg`.

=== "Remove"

    ```
    addons remove led-effect
    ```

    `addons uninstall` also works. Moonraker and Klipper restart afterwards. Remove the addon's sections from `printer.cfg` too, or Klipper will fail to start with an unknown config section.

=== "Init"

    Rebuilds the update manager entries for installed addons:

    ```
    addons init
    ```

    COSMOS runs this automatically every time Moonraker starts, so you normally don't need it. Run it manually if an installed addon is missing from the update manager, then restart Moonraker.
## Updates

Installed addons appear in the web interface's update manager alongside COSMOS components, so you can update them from there. COSMOS sets this up automatically each time Moonraker starts.
