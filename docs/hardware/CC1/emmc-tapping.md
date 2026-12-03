# CC1 eMMC Tapping

The CC uses its eMMC module in 4-line mode. VCCQ and VCC are shorted together to 3.3v.
During tapping, the MCU must be powered down and/or held in reset with the onboard button.

|EMMC Pin|Tap Point|PCB Side|Remarks|
|-------|--------|----|----|
|VCC/VCCQ|Any 3v3 line, or R28 opposite pad from D3 tap point|
|GND|The board's GND|
|CMD|R32|Bottom|The pad next to the "R"|
|CLK|R167|Bottom|The pad next to the "7"|
|D0|R51|Bottom|The pad opposite from the text|
|D1|R53|Top|The pad closer to the crystal|
|D2|R52|Bottom|The pad opposite from the text|
|D3|R28|Bottom|The pad toward the text|

## Top side traces & tap points

‎|‎
---|---
![Top-side eMMC tap points](assets/EMMCTapPointsTOP.png){ width="400" }|![Top-side eMMC tap point detail](assets/EMMCTapPointsTOP2.jpg){ width="400" }
/// caption
Credit to thijskunst and rabirx on the OpenCentauri Discord.
///

## Bottom side traces & tap points

‎|‎
---|---
![Bottom-side eMMC tap points](assets/EMMCTapPointsBOTTOM.png){ width="400" }|![Bottom-side eMMC tap point detail](assets/EMMCTapPointsBOTTOM2.jpg){ width="400" }
/// caption
Credit to thijskunst and rabirx on the OpenCentauri Discord.
///