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


