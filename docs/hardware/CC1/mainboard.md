# CC1 Mainboard

Metric|Value
---|---
SoC|AllWinner R528-S3
Memory|128 MB in-chip
Storage|8gb eMMC
Stepper drivers|TMC2209
Part Number|EF-M2-V1.2.045 after 2/2026
	   |EF-M2-V1.2.084 before 2/2026


### EF-M2-V1.2.045 Mainboard
Front|Back
---|---
![Mainboard image](./assets/centauri-mobo.jpg){ width="800" }|![Mainboard back image](./assets/centauri-mobo-back.jpg){ width="800" }
Credit to Morgyn on the OpenCentauri Discord.|Credit to Thijskunst on the OpenCentauri Discord.

### EF-M2-V1.2.084 Mainboard

A revised mainboard with an alternate QUETEL FCU760K-NL Wi-Fi chip went into production at some point between August and October 2026.

Front|Back
---|---
![Mainboard front image](./assets/Centauri-mobo-m084.jpg){ width="750" }|![Mainboard back image](./assets/m045_wifi.jpg){ width="400" }
/// caption
EF-M2-V1.2.084 mainboard with a close-up of the alternate QUETEL FCU760K-NL Wi-Fi chip in the middle. Compare it with the EF-M2-V1.2.045 Wi-Fi chip on the right. Credit to briantdaniel on the OpenCentauri Discord.
///

## Mainboard Pins

![Mainboard diagram](./assets/cc1revised_diagram.svg){ width="1600" }
/// caption
Credit to Morgyn and Baconmilkshake on the OpenCentauri Discord.
///

=== "24V Input"
    Type: 2-Pin Barrier terminal with 9.6mm pin pitch

    |pin nr|marking|Function|remarks|
    |--|---|----|---|
    |1| - | GND |Closest to the stepper connectors|
    |1| + | +24V |Do not overtighten; the terminal is very flimsy|

=== "Steppers X,Y,Z"
    Type: JST-**XHB**-4P

    |pin nr|marking|Function|remarks|
    |--|---|----|---|
    |1| 2B|2B||
    |2| 1A|1A||
    |3| 2A|2A||
    |4| 1B|1B||

=== "Filament Sensor"
    Type: JST-**XHB**-3P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| S | Signal | **3.3v** when filament is detected|
    |2| - | GND ||
    |3| + | +5V ||

=== "Chamber Temp (BOX-T)"
    Type: JST-**XHB**-2P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| none | PB13 |standard NTC100k B3950|
    |2| none | GND ||

=== "Light"
    Type: JST-**XHB**-2P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| + | +24V | Max 1A |
    |2| - | PG15|GND_PWM|

=== "Side Fan (FAN-1)"
    Type: JST-**XHB**-2P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| + | +24V | MAX 1A|
    |2| - | PG17 |GND_PWM|

=== "Exhaust Fan (BOX-F)"
    Type: JST-**XHB**-2P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| + | +24V | MAX 1A|
    |2| - | PG18 |GND_PWM|

=== "Camera"
    Type: JST-**XHB**-4P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| GND | GND | Standard USB port with a JST connector|
    |2| DP | USB-DP ||
    |3| DM | USB-DM ||
    |4| 5v | +5V ||

=== "UART0"
    Type: JST-**XHB**-2P + 4-Pin 2.54mm pin header

    JST: JST-*XHB*-2P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| TX | RS232-TX | connected to 4-pin header|
    |2| RX | RS232-RX |

    4-Pin Header:

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| GND | GND | square pad |
    |2| TX | RS232-TX |
    |3| RX | RS232-RX |
    |4| 5v | +5V | J4 marking|

=== "FEL"
    4-Pin Header:

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| 5V | 5V | square pad |
    |2| UP | DP |
    |3| UM | DM |
    |4| GND | GND | J4 marking|

=== "CANVAS"
    Type: JST-**XHB**-5P
    External port: AMS port 2x2 Micro-Fit 3.0

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| 24V  | +24V | 24v for motors inside the MMU|
    |2| GND | GND ||
    |3| 5V | +5V | 5v can be turned off to reset MCU in the MMU |
    |4| DM | USB-DM | standard usb 2.0 |
    |5| DP | USB-DP | |

=== "USB-C → Extruder Board"
    Type: USB-C (USB 2.0 only)

    !!! warning
        Do not plug in anything other than the extruder board. This type-C connector has 24V VCC instead of 5V. Anything you plug in WILL GET FRIED!!

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |A1/12 |none | GND  | |
    |A2/B11 | | NC | |
    |A3/B10 | | NC | |
    |A4/B9 | | **24V!** Vbus | Switched 24V |
    |A5/B8 | | A5=CC1  B8=SBU2 | not used |
    |A6/B7 | |USB 2.0 DP | |
    |A7/B6 | |USB 2.0 DM | |
    |A8/B5 | | A8=SBU1  B5=CC2 | not used |
    |A9/B4 | | **24V!** Vbus | Switched 24V |
    |A10/B3| | NC | |
    |A11/B2| | NC | |
    |A12/B1| | GND | |

=== "Display"
    Type: xx Pin FFC

    RGB888 display + touch\
    ``unknown pinout``

=== "Front USB"
    Type: USB-A

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| GND | GND | Standard USB-A port|
    |2| DP | DP ||
    |3| DM | DM ||
    |4| 5v | +5V ||

=== "Z-Endstop (EXT)"
    Type: JST-**XHB**-3P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| | +24V||
    |2| | GND||
    |3| | PG8 |3.3V pullup, LOW/0v when bed is not in sensor|

=== "Mainboard Fan (BFAN)"
    Type: JST-**XHB**-3P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1|  | +24V ||
    |2|  | PG16 | GND_PWM, controlled by MCU|
    |3|  | PG6 | Tachometer |

=== "Bed MCU (RS-232)"
    Type: JST-**XHB**-5P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| 24V | +24V | Not used on the leveling MCU board|
    |2| GND | GND |
    |3| 5V | +5V | 5v is switched to reset the bed MCU |
    |4| TX | TX||
    |5| RX | RX||

=== "Bed Heater (HBED)"
    Type: JST-**XHB**-2P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1| - | PG13 | GND_PWM, controlled by MCU|
    |2| + | +24V||

=== "Bed Temp Sensor (BED-T)"
    Type: JST-**XHB**-2P

    |pin nr|marking|pin|remarks|
    |--|---|----|---|
    |1|  | PB14 |  NTC100k B3950|
    |2|  | GND ||
