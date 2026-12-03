# CC1 Miscellaneous

## Fan Box

Metric|Value
---|---
Fan manufacturer| Shenzhen Hua Xinrong Plastic Electronics Co., Ltd
Auxiliary fan type|7530mm radial fan, 2 pin
Auxiliary fan P/N|EFC-07E24W
Auxiliary fan power|0.65A @ 24V
Auxiliary fan speed|
Exhaust fan type|8020 radial fan, 2 pin
Exhaust fan P/N|EFC-08D24M
Exhaust fan power|0.15A @ 24V
Exhaust fan speed|
Mainboard fan type|4020 axial fan, 4 pin
Mainboard fan P/N|EFS-04024L
Mainboard fan power|0.10A @ 24V
Mainboard fan speed|6,200 RPM

!!! note
    Mainboard fan speed was measured using [COSMOS](../../klipper-conversion/cosmos/cosmos.md) and may underestimate the actual speed. Oscilloscope tach testing is pending.

## LED strips

Metric|Value
---|---
Configuration|Parallel
Voltage|24V
Current|58 mA (29 mA per strip)
Power|1.4W

## Chamber Thermistor

The Centauri Carbon uses an NTC100k thermistor to monitor chamber temperatures. Because it is mounted to the aluminum frame with a steel screw, it may read 4-7C cooler than the chamber air temperature due to thermal coupling with the frame.
