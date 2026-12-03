# CC2 Miscellaneous

## Aux Fan

Metric|Value
---|---
Auxiliary fan type|Custom 12032 radial fan, 4 pin (tach+5V PWM)
Auxiliary fan manufacturer| Shenzhen Hua Xinrong Plastic Electronics Co., Ltd
Auxiliary fan P/N|EFC-12J24H
Auxiliary fan power|0.8A @ 24V
Auxiliary fan speed|

The CC2 auxiliary fan is mounted on the left panel and draws air from the lower half of the chamber. This allows it to be used for heat soaking the printer and reduces external noise compared to the CC1 auxiliary fan, which draws air from outside. It is secured to the chamber wall with VHB tape. Like the CC2 toolhead fan, it is a custom fan with an integrated injection-molded duct.

Front|Back
---|---
![CC2 Aux fan](./assets/cc2_auxfan.jpg){ width="500" }|![CC2 Aux fan rear](./assets/cc2_auxfan2.jpg){ width="500" }
/// caption
Aux fan exterior. Credit to Savion on the OpenCentauri Discord.
///
Front|Back
---|---
![CC2 Aux fan inner front shell](./assets/cc2_auxfan3.jpg){ width="500" }|![CC2 Aux fan inner rear shell](./assets/cc2_auxfan4.jpg){ width="500" }
/// caption
Aux fan inner shell. Credit to Savion on the OpenCentauri Discord.
///

## Exhaust/filtering system
Metric|Value
---|---
Exhaust fan type|12025 axial fan, 4 pin (tach+5V PWM)
Exhaust fan manufacturer| Shenzhen Hua Xinrong Plastic Electronics Co., Ltd
Exhaust fan P/N|EFC12E24W
Exhaust fan power|0.5A @ 24V
Exhaust fan speed|


The exhaust/filtering system on the CC2 uses a servo to open or close a shutter system to switch between exhaust and recirculation filtering.

![Filtering module](./assets/cc2_exhaust.jpg){ width="600" }
/// caption
Credit to keefe826 on the OpenCentauri Discord.
///
![Filtering module with filter installed](./assets/cc2_exhaust2.jpg){ width="600" }
/// caption
Credit to keefe826 on the OpenCentauri Discord.
///


## Chamber Thermistor
The CC2 presumably uses the same NTC100K thermistor as the CC1. However, it has been relocated from the rear-right vertical extrusion to a position near the plastic components that secure the rear leadscrew.