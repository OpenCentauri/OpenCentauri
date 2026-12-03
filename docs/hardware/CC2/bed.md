# CC2 Bed

!!! Danger
    The bed runs on mains AC power at 110/220 V. **These voltages may be lethal.** Exercise extreme caution around the bed and SSR board.

## Bed Heating SSR Board

[Like the CC1](../CC1/bed.md#bed-heating-ssr-board), the CC2 uses a solid-state relay (SSR) board to control the mains-powered bed heater.

Front|Back
---|---
![SSR board image](./assets/SSR1.jpg){ width="525" }|![SSR board back image](./assets/SSR2.jpg){ width="600" }


![Mainboard diagram](./assets/cc2ssr_diagram.jpg){ width="500" }
/// caption
Credit to Savion on the OpenCentauri Discord.
///

## Bed Leveling Board
Front|Back
---|---
![Bed board image](./assets/cc2bed1.jpg){ width="550" }|![Bed board back image](./assets/cc2bed2.jpg){ width="500" }

The bed has its own Klipper MCU and pressure sensors, [similar to the CC1](../CC1/bed.md#bed-leveling-board). However, the CC2 board uses a single amplifier IC for strain gauge polling instead of the four discrete HX711 amplifiers used on the CC1.

## Bed MCU

Metric|Value
---|---
MCU|STM32F402RCT6
Vendor Id|
Product Id|
Device BCD|
Product|
Manufacturer|

## Hardware
Metric|Value
---|---
Resistance|~48.4Ω
Operating Voltage| 220V/110V
Power|1000W (220V)/250W (110V)
Safety mechanisms|Gnd Present, Thermal Fuse
Thermistor type|NTC100K
Thickness|3mm aluminum plate, 1.5mm magnetic sheet
Strain gauge|4 wire Wheatstone bridge
Strain gauge amplifier|