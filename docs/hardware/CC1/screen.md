# CC1 Screen

![Screen back](./assets/centauri-screen.jpg){ width="600" }
/// caption
Credit to rabirx on the OpenCentauri Discord.
///

The screen is a generic `0430A046-I1I1100` LCD screen (capacitive touch screen version). The display is driven directly by the Allwinner SoC. The LCD and digitizer connect to the rear PCB through a 40-pin TFT flexible printed circuit (FPC) and a six-pin touch FPC. The rear PCB adapts both connections to a 41-pin flexible flat cable (FFC) that carries touch and display information to the mainboard. Connecting the display to other devices is difficult, but possible with a standard TFT adapter and appropriate GPIO pins, as shown below.

![Screen pinout](./assets/screenpinout.jpg){ width="600" }
/// caption
40-pin FPC pinout from the raw display panel. Credit to Jamesturton on the OpenCentauri Discord.
///


![CC1 display connected to a Raspberry Pi](./assets/piscreen.jpg){ width="600" }
/// caption
CC1 display functioning with a Raspberry Pi using a 40-pin TFT breakout board. Credit to Jamesturton on the OpenCentauri Discord.
///