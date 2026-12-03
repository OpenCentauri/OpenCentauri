# CC2 Camera

The CC2 camera has minor differences from the various CC1 camera revisions.

Metric|Value
---|---
Resolution|720p(1280x720)
Aspect Ratio|16:9
Max Refresh Rate|30 Hz
Focus|Fixed (glued barrel adjustment)
FOV|90-110°?
Exposure|Auto
PCB Dimensions|30mmx30mm
Connector|4 pin JST-ZH (1.5mm pitch)
Communication Protocol|USB 2.0
Display Name|"Integrated Camera"
Listed Power|500 mA @5Vs
USB Transceiver|
Flash|

## Camera Revisions
At least two revisions of the Centauri Carbon 2 camera PCB exist. The most recent
version (V1.0.30D) was delivered to a customer to replace a faulty V1.0.30B module
and uses a different camera SoC. It has a wider field of view and appears to output
3:2 video compressed to 4:3. Several passive components on the front of the PCB have
also been relocated. Other changes have not yet been documented.

# V1.0.30B
Front|Back
---|---
![Camera front image](./assets/camerafront.jpg){ width="800" }|![Camera back image](./assets/cameraback.jpg){ width="800" }
/// caption
Credit to chiaia on the OpenCentauri Discord.
///

# V1.0.30D
Front|Back
---|---
![Camera front image](./assets/camera2front.jpg){ width="800" }|![Camera back image](./assets/camera2back.jpg){ width="800" }
/// caption
Credit to AdequateToodles on the OpenCentauri Discord.
///

## Camera Pins
Pin|Value
---|---
1/GND| GND
2/DP| D+
3/DN| D-
4/5V| +5v