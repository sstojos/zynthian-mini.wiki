Zynthian Mini is minimalistic approach to build zynthian synthesizer that should be cheap and easy to assemble but still covering most of zynthian synth capabilities including latest 5" screen.

This is not another professional build of a zyntnhian synth. If you are looking for that go to [zynthian web site](https://zynthian.org/) and purchase one there. This zynthian mini is lucking capabilities such as audio-in, TRS audio connectors, does not come with the best in class DAC for audio out, does not have rigid metal case neither it is thoroughly tested.

The main features of zynthian MINI are:
- include encoders and there swicthes controlled in the same way as zynthian v4 and v5 using the MCP23017 i/o extender
- include MIDI IN, OUT and THRU
- include AUDIO OUT (PMC5102 DAC) using very affordable i2S card
- does not have cables apart form very short 40 ribbon cable for v2 version that is used to connect to raspberry pi. 
- does not need the case to start with
- most of connectors are easy to reach

There are several version of zynthian MINI.

- First beta version should not be used because it has the same features as v1 version and requrie additional button switch fix to get it fully working.

- V1 version has 4 additional push buttons (similar to version 4). It also has raspberry pi fixed to screen screws and therefore rpi connectors are harder to reach because they are not aligned to the edge of the PCB.

- V2 version has 

  - 20 push buttons (similar to zynthian v5), 

  - has raspberry pi fixed onto PCB with connectors aligned to edge of the PCB for easy reach

  - has additional HAT connector and holes for mountings so that additional RPI hardware can be added (e.g a different sound card)

  - has additional connectors for soldering RCA or 1/4 Neutrik type of connectors for audio out so that it is more rigid connection instead of using small stereo connector that comes with audio card.

Each version has its own github branch. Each version has also its own wiki page for assembling instructions.

Click on the links bellow for more information.

V1 assembling instructions:
* [Assembling instructions](https://github.com/sstojos/zynthian-mini/wiki/Assembling-instructions)
* [Components required](https://github.com/sstojos/zynthian-mini/wiki/Components-required)
* [Configuring Zynthian mini](https://github.com/sstojos/zynthian-mini/wiki/Configuring-Zynthian-mini)
* [PCB version 1 fix](https://github.com/sstojos/zynthian-mini/wiki/PCB-version-1-fix)