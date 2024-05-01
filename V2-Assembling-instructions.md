To assemble zynthian mini V2 version you will require:

* PCB that need to be produced based on KiCad design in this repository. You can find it inside master repository hadrware KiCad folder. https://github.com/sstojos/zynthian-mini/tree/main/hardware-KiCad
* All components that need to be soldered to PCB and screen. For detail list of all components check [[V2 Components required|V2 Components required]] page.
* Raspberry Pi 4

NOTE: Do not be confused that some of the  instruction images shown here do not fully align to V2 PCB layout. This is because they are taken with original V2 PCB that had few issues that are now fixed and therefore some small change will be there. Always read the label of the component on the PCB if confused.

First get PCB and all components sorted  by their type. Check their values using digital multimeter to make sure that you have them properly sorted.

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/components_v2.JPEG)

Heat up the solder iron and make sure that its tip is clean. If not put some solder on it and clean it with wet sponge. It has to be shiny silver tip.

Start by soldering back side of the PCB. Order of soldering is always from smallest to tallest components. 

First solder resistors and diode and microchips such as Digital optocoupler (H11L1M), hex inverting schmitt trigger (74HCT14) and I/O Expander  (MCP23017). Pay attention to orientation of these microchips.

![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/soldering-step-1.png)

Then solder film and ceramic and film capacitors at the back (orientation not important - they are non polarized).

![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/soldering-step-2.png)

Then solder film and ceramic capacitors at the front (orientation not important - they are non polarized).

![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/soldering-step-3.png)

Then solder female and male headers

![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/soldering-step-4.png)

Then solder two electrolytic capacitors. Pay attention to their orientation. 

![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/soldering-step-5.png)

Then solder sound card. First solder male header pins that came with the card and the solder it to PCB board. 

![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/soldering-step-6.png)

Make sure that you have cut sound card pins - they are too long and they will touch the screen if you leave them as it is.

![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/soldering-step-7.png)

Then solder three MIDI connectors.

![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/soldering-step-8.png)

Then solder the switches.

![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/soldering-step-9.png)

Finally solder the encoders. After soldering them cut any excess wires because that side will be very close to RPI heatsink so any contact to it must be avoided.

![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/soldering-step-10.png)

You have finished the hard part - soldering. Now you just need to assemble everything together.

This instruction here are just assembling everything for testing. You should test it before assembling into the case.

First remove two screen posts that are not necessary and could touch some of the PCB components.

![Assembling](https://github.com/sstojos/zynthian-mini/blob/main/resources/screen_post_removal.png)

Then connect longer cable that comes with a screen to the screen and attach the screen to PCB. 

![Assembling](https://github.com/sstojos/zynthian-mini/blob/main/resources/screen_cable.png)

Then screw appropriate hex mounts to PCB for Raspberry Pi. Do not connect Raspberry Pi yet. The type of hex mounts will depend on heatsink that you use. Also connect the screen cable to RPI. 

![Assembling](https://github.com/sstojos/zynthian-mini/blob/main/resources/rpi_screen_cable.png)

Then connect heatsink to raspberry pi.

![Assembling](https://github.com/sstojos/zynthian-mini/blob/main/resources/rpi_cooler.png)

Then connect raspberry Pi to PCB.

![Assembling](https://github.com/sstojos/zynthian-mini/blob/main/resources/rpi_to_pcb.png)

Now go to [V2 Configuring Zynthian mini](https://github.com/sstojos/zynthian-mini/wiki/V2-Configuring-Zynthian-mini) to configure Zynthian mini V2 hardware.

Once everything is configured and working it is a time to put zynthian into the enclosure. Instructions how to create one and how to assembly zynthian mini into it can be found inside [V2 enclosure](https://github.com/sstojos/zynthian-mini/wiki/V2-enclosure) page.