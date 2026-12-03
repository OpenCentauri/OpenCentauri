# Camera Replacement

!!! note

    The mounting location for the stock camera can accommodate up to 42mmx42mm.
    Use of a wider replacement camera module is possible if the module is shifted
    toward the rear of the printer, but the maximum height is fixed.

!!! warning

    Make sure your replacement camera has a wide FOV (>90°) to see the whole build plate.

Replacement of the stock camera with other USB cameras has been tested with at least
two webcam PCBs, and the Centauri Carbon web interface works with multiple different camera
resolutions and aspect ratios, including 1080p — higher than the resolution of the
stock camera. You can replace just the PCB if
the same connector is used, although JST-ZH connectors are very uncommon on consumer
cameras other than Arducam cameras and adapter boards. Alternatively, the replacement webcam's
cable may be cut and soldered onto the CC camera cable.

See the [CC1 Camera](../hardware/CC1/camera.md) page for the stock camera pinout.

![Replacement cameras used](../hardware/CC1/assets/camerasummary.jpg){ width="600" }
/// caption
Alternate webcam PCBs used during testing.
///

Camera resolution, image clarity, and brightness may vary.

![Test captures](../hardware/CC1/assets/cameracomparison.jpg){ width="800" }
/// caption
Screenshots from the Centauri Carbon web interface with alternate cameras attached.
Because of the temporary wiring, the 1080p Fanniko PCB was aimed directly upward from the bed during testing. This verified operation at a higher resolution than the stock camera.
Credit to baconmilkshake on the OpenCentauri Discord.
///
