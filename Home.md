Zynthian Mini is minimalistic approach to build zynthian synthesizer that should be cheap and easy to assemble but still covering most of zynthian synth capabilities including latest 5" screen.

This is not another professional build of a zyntnhian synth. If you are looking for that go to [zynthian web site](https://zynthian.org/) and purchase one there. This zynthian mini is lucking capabilities such as audio-in, TRS audio connectors, does not come with the best in class DAC for audio out, does not have rigid metal case neither it is thoroughly tested.

The main features of zynthian MINI are:
- include encoders and there swicthes controlled in the same way as zynthian v4 and v5 using the MCP23017 i/o extender
- include MIDI IN, OUT and THRU
- include AUDIO OUT (PMC5102 DAC) using very affordable i2S card
- does not need any cabling inside (V1 require a short 40 pin ribbon cable). 
- does not need the case to test it but it include design of two type of enclosure
  -- simple enclosure that only cover the top and bottom part of the device that can be also produced in the same way as PCBs
  -- full enclosure that can be 3d printed
- all connectors are easy to reach (V1  does not have RPI connectors aligned to the edge of the PCB)

There are two versions of zynthian MINI.

## Zynthian Mini V1

![Zynthian Mini V1 Top](https://github.com/sstojos/zynthian-mini/blob/main/resources/zynthian_mini_v1_top.png)

V1 version has 4 additional push buttons (similar to official zynthian V4). It also has raspberry pi fixed to screen screws and therefore rpi connectors are harder to reach because they are not aligned to the edge of the PCB.

Zynthian Mini V1 design artifacts (PCB and case) are hosted inside its own branch called [1-4-buttons-no-audio-in](https://github.com/sstojos/zynthian-mini/tree/v1-4-buttons-no-audio-in)

## Zynthian Mini V2

![Zynthian Mini V1 Top](https://github.com/sstojos/zynthian-mini/blob/main/resources/zynthian_mini_v2_top.png)

- V2 version has 

  - 20 push buttons (similar to zynthian v5), 

  - has raspberry pi fixed onto PCB with connectors aligned to edge of the PCB for easy reach

  - has additional HAT connector and holes for mountings so that additional RPI hardware can be added (e.g a different sound card)

  - has additional connectors for soldering RCA or 1/4 Neutrik type of connectors for audio out so that it is more rigid connection instead of using small stereo connector that comes with audio card.

Zynthian MINI V2 design artifacts (PCB and case) are hosted inside the [main](https://github.com/sstojos/zynthian-mini) branch.

## Other Info

This repo also include first "V1 beta" version that should not be used because it has the same features as V1 version and require additional buttons fix to get it fully working. It is hosted in this repository simple for historical reasons

Follow navigation section on the on right for more information of each version.