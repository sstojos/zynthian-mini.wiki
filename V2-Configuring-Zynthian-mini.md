Download the latest zynthian development branch from os.zynthian.org following this [link](https://os.zynthian.org/2023-06-03-zynthianos-stable-2306.zip).

Flash this image to sd card with a size of at least 32GB. 

Put the SD card into raspberry Pi and connect zynthian mini to power by connecting USB-C power adapter to Raspberry Pi board. Use correct power adapter.

Optionally you can also connect zynthian mini to network using network cable attached to Raspberry Pi.

Wait for zynthian to start. Zynthian screen will be wrongly oriented, encoders and their push button will not work. Also none of 20 additional push buttons will work. For all this to be configured we need first to get all latest software updates that will also include required options to configure zynthian mini v2.

## Connect to zynthian web UI to update zynthian software

If you have not connected zynthian to your network using network cable you will need to configure zynthian wifi first. You can do this on the screen even though screen is wrongly oriented by 
  * touching the top corner of the screen 
  * selecting admin option
  * selecting wifi enable option
  * selecting your network
  * entering your wifi password

You will need to find out zynthian IP address by long touching top left corner of the screen where it says "Mixer" which will open the admin page and then scroll down to Network info. Select network info where you will be able to see IP address if zynthian is properly connected to your network.

Open browser on another computer and type zynthian IP addrese into browser's address bar. You will be prompted to login to zynthian web configuration UI. Oram default password is "opensynth".

## Update zynthian oram software

After loging to zynthian web configuration UI click on "Software" from top navigation bar and click on "Update". 

![zynthian web admin UI](https://github.com/sstojos/zynthian-mini/blob/main/resources/config-step-01.png)

Wait until the software is updated. You need to make sure that it says "Update Complete" at the end of the logs.

![zynthian web admin UI](https://github.com/sstojos/zynthian-mini/blob/main/resources/config-step-02.png)

Once you have updated the software restart the zynthian by clicking "System" option from top navigation and then selecting "Reboot".

![zynthian web admin UI](https://github.com/sstojos/zynthian-mini/blob/main/resources/config-step-03.png)

![zynthian web admin UI](https://github.com/sstojos/zynthian-mini/blob/main/resources/config-step-04.png)

## Configuring zynthian mini v2 as a kit 

Once zynthian oram software is updated and zynthian restarted you can configure most of zynthian MINI hardware simple by selecting the Mini V2 Kit. To do that click on "Hardware" from top bar navigation and select Kit option. On this screen select "Mini V2" kit and Save.

![zynthian web admin UI](https://github.com/sstojos/zynthian-mini/blob/main/resources/config-step-05.png)

Once it is saved you will need to click on restart at the bottom of the Save page.

![zynthian web admin UI](https://github.com/sstojos/zynthian-mini/blob/main/resources/config-step-06.png)

Now all hardware is configured and should work properly. Screen orientation should be correct, proper sound card selected, all encoders and switches should work properly. What is left is just few screen UI adjustments.

## Adjusting UI for Zynthian layout

Zynthian Mini V2 has all encoders on the right and therefore corresponding UI widgets need to be always on the right instead of left and right that is default configuration. Also by default cursor is visible which is not necessary when there is a touch screen. To set these two options click on "Interface" from top navigation bar and select "UI options". On this screen set the field called "Graphic layout" to "Knobs at right side (Z2, V5, MINI)" and also deselect "Enable cursor" option.

![zynthian web admin UI](https://github.com/sstojos/zynthian-mini/blob/main/resources/config-step-07.png)

Restart the Zynthian mini after the all configuration is done.