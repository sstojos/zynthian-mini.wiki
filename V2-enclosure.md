Zynthian MINI V2 can be enclosed to either:

* 3d printable case that will fully enclose all parts
* PCB produced top and bottom covers that is easier to acquire but will not fully protect the zynthian internals.

## 3D printable case

Zynthian MINI V2 3D printable case consists of four parts:

  * Top   
    This is most important part because it encloses all internal parts together. You can print just a this part and have zynthian mini much more secured then just standing on stand offs.  
  * Bottom  
    Bottom part closes the bottom of the case and comes with opening for the SD Card.
  * SD card door  
    This is a SD card door that is attached to bottom part for easy access to zynthian's raspberry pi SD Card.
  * Legs  
    These are small legs that are attached (glued) to the bottom part. They are designed to be a separate part from bottom part so that bottom part can be placed to printing bed and sliced without too much additional support.

### 3D printing instructions

Download all four parts from zynthian MINI V2 github repository.
* [top.stl](https://github.com/sstojos/zynthian-mini/blob/main/CAD/top.stl)
* [bottom.stl](https://github.com/sstojos/zynthian-mini/blob/main/CAD/bottom.stl)
* [sd-card-door.stl](https://github.com/sstojos/zynthian-mini/blob/main/CAD/sd-card-door.stl)
* [leg.stl](https://github.com/sstojos/zynthian-mini/blob/main/CAD/leg.stl)

Print first the following parts together top, sd card door and four leg parts by:

* importing them to printer's slicing software
* lay the top side of top.stl part the printer onto the printer bed 
* lay the top side of sd-card-door.stl part onto the printer bed 
* leave legs as the are
* arange all part nicesly (you cna use slicers auto araneg feature)
* paint "zynthian mini" logo with no support instructions - there is not need to add support and additional support will jsut be very hard to remove from such a tiny letters.
* slice it with 15% infill and with support

This will take around 3:30 hours to print on these days commodity printers that can easily do 250mm/s such is Elegoo Neptune 4.

Then print bottom part. Use the same settings as for top part. The rest will be printed much quicker.

### Assembling all parts into 3D printed case

## PCB top and bottom covers

