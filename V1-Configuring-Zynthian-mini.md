Connect zynthian mini to power by connecting USB-C power adapter to Raspberry Pi bord. Use correct power adapter.

Connect zynthian mini to network using network cable attached to Raspberry Pi.

Wait for zynthian to start. Zynthian screen will be wrongly oriented, encoders and their push button will not work. Also 4 additional push buttons will not work. All this will need to be configured inside zynthian web UI.

## Connect to zynthian web UI

On another device on the same network open browser and type zynthian IP address in the address bar.

You will need to find out zynthian IP address by going to your internet hub admin UI and go to screen where it shows connected devices. Another way to find out zynthian IP address is long touch top left corner of the screen where it says "Mixer" which will open the admin page and then scroll down to Network info. Select network info where you will be able to see IP address if zynthian is properly connected to your network.

You will be prompted to login. Depending on the zytnhian image that you flashed to SD card you will have different default passwords. Go to official zynthian wiki page to find this out.

This is the screen shot of the zynthian web admin UI:

![zynthian web admin UI](https://github.com/sstojos/zynthian-mini/raw/v1-4-buttons-no-audio-in/resources/beta-photos/config-1.png)

The main hardware configuration sections that need to be configured for Zynthian mini are inside the red boxes.

## Configure screen orientation

* On Zynthian web admin UI home screen click on Display inside Hardware section to go to display admin page. 

* Select "MIPI DSI 800x480 (inverted)" inside the drop down options.

* Click on Save and wait for save to finish.

* Go back to home screen by clicking Zynthian logo on the top right corner.

## Configure sound card

* On Zynthian web admin UI home screen click on Audio inside Hardware section to go to audio admin page. 

* Select "Hifiberry Dac+ Light" inside the drop down options.

* Click on Save and wait for save to finish.

* Go back to home screen by clicking Zynthian logo on the top right corner.

## Configure encoder and push button wiring 

* On Zynthian web admin UI home screen click on Wiring inside Hardware section to go to wiring admin page. 

* Select "Mcp23017 Zynaptik-3 Zynface" inside the "Wiring Layout" drop down options.

* Click on Advance view on top right corner

* Make sure that 0x21 is inside "MCP23017 I2C Address".

* Select what actions you would like to be associated to bottom push switches by selecting one of the option inside "Customization Profile".  I use V4 Arrows which is the same as V5.

* Click on Save and wait for save to finish.

* Go back to home screen by clicking Zynthian logo on the top right corner.

## Configure UI graphics for right encoders layout

* Select "UI Options" from Interface drop down on the top of Zynthian web admin home page.

* Find a field called "Graphic layout" inside "Graphic and Usability" section.

* Select "Knobs at right (Z2 & V5)"

* Click on Save and wait for save to finish.

* Go back to home screen by clicking Zynthian logo on the top right corner.

## Restart

Restart the Zynthian mini after the all configuration is done.


