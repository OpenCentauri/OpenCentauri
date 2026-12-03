# CC1 Bed

!!! Danger
    The bed runs on mains AC power at 110/220 V. **These voltages may be lethal.** Exercise extreme caution around the bed and SSR board.

## Bed Heating SSR Board

The CC1 uses a solid-state relay (SSR) board to control the mains-powered bed heater.

Front|Back
---|---
![SSR board image](./assets/SSR1.jpg){ width="525" }|![SSR board back image](./assets/SSR2.jpg){ width="600" }


![Mainboard diagram](./assets/ssr_diagram.svg){ width="500" }
/// caption
Credit to Morgyn on the OpenCentauri Discord.
///

## Bed Leveling Board
![Bed overview](./assets/centauri-bed-overview.jpg){ width="600" }
/// caption
Credit to rabirx on the OpenCentauri Discord.
///

![Bed underside](./assets/bed1.jpg){ width="600" }
/// caption
Credit to baconmilkshake on the OpenCentauri Discord.
///


Front|Back
---|---
![Bed board image](./assets/centauri-bed.jpg){ width="800" }|![Bed board back image](./assets/centauri-bed-back.jpg){ width="800" }
/// caption
Credit to rabirx on the OpenCentauri Discord.
///

The bed has its own Klipper MCU and pressure sensors.

The bed leveling board connects to the mainboard over a serial connection (not USB) — see the **Bed MCU (RS-232)** tab on the [mainboard pinout](./mainboard.md) for connector details.

## MCU

Metric|Value
---|---
MCU|STM32F402RCT6
Vendor Id|1d50
Product Id|614e
Device BCD|2.00
Product|STM32 Virtual ComPort
Manufacturer|ShenZhenCBD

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
Strain gauge amplifier|HX711