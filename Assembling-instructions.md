To assemble zynthian mini you will require:

* PCB that need to be produced based on KiCad design in this repository
* All components that need to be soldered to PCB, screen and cable. For detail list of all components check [[components required|Components required]] page.
* Raspberry Pi 4

Note: If you have version 1 you will need to fix PCB error for push switches. PCB version is printed bellow Zynthian Mini logo. Read how to do this here [[here|PCB version 1 fix]].

First get PCB and all components sorted  by their type. Check their values using digital multimeter to make sure that you properly sorted.

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/components.jpg)

Heat up the solder iron and make sure that its tip is clean. If not put some solder on it and clean it with wet sponge. It has to be shine silver tip.

Start by soldering back side of the PCB. Order of soldering is always from smallest to tallest components. 

First solder resistors and diode.

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/assembly-step-1.png)

Then solder microchips such as Digital optocoupler (H11L1M), hex inverting schmitt trigger (74HCT14) and I/O Expander  (MCP23017). Pay attention to orientation of these microchips.

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/assembly-step-2.png)

Then solder film and ceramic capacitors (orientation not important - they are non polarized).

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/assembly-step-3.png)

Then solder sound card. First solder male header pins that came with the card and the solder it to PCB board. Solder at the same time also 2x20 male header pins connector for Raspberry Pi.

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/assembly-step-4.png)

Then solder two electrolytic capacitors. Pay attention to their orientation. 

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/assembly-step-5.png)

Then solder three MIDI connectors.

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/assembly-step-6.png)

You have now finished soldering components that are placed on the bottom part of PCB. Now it is the time to solder encoders and push buttons on the top side of the PCB.

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/assembly-step-7.png)

You have finished the hard part - soldering. Now you just need to assemble everything together.

First connect short cable that comes with a screen to the screen. Then screw small hex mounts for Raspberry Pi. Do not connect Raspberry Pi yet. Finally connect PCB to the screen using 4 long 25mm hex screens. Make sure that screen cable went through the PCB opening as on the photo bellow. Do not be confused that screen top is on the bottom. We will fix this wrong orientation in Zynthian config. It has to be like that so that Raspberry Pi USB and network  connections are easy to reach screen cable is easy to connect. The same orientation of the screen is on the original Zynthian V5.

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/assembly-step-8.png)

Now attach Raspberry Pi to the screen with small M2.5 screws that came with the screen. Make sure that you have flashed latest stable Zynthian image to micro SD card and you have inserted micro SD card into Raspberry Pi before assembling. You can read more about flashing synthon image on Zynthian wiki.

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/assembly-step-9.png)

Finally connect screen cable to PCB and PCB and Raspberry Pi with short ribbon cable.

 ![Components](https://github.com/sstojos/zynthian-mini/blob/main/resources/beta-photos/assembly-step-10.png)

Now go to [[configuring zynthian|configuring zynthian]] page to configure Zynthian mini hardware.




