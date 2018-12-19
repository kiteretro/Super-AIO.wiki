# LCD 640x480
Fitting this LCD is not as simple as the normal 320x240 one due to it being slightly wider than the case and also the one edge of the LCD is quite thick. **You do not have to follow all these steps or make the modifications** if you don't want to, however you may see some of the metal/black stuff through the LCD cutout. These steps are mainly to try and reduce that, but it's not that easy..

![Quality](https://github.com/geebles/Super-AIO/raw/master/docs/IMAGES/SAIO/PRODUCTS/LCD_640x480/12.jpg)

### Benefits
* Higher resolution
* Better game scaling up

### Disadvantages
* Harder to fit (it's physically too wide)
* Harder to add supports to
* Lower overall brightness
* Lower vibrancy
* Games don't actually run higher than 320x240, only menus in retropie would be clearer

## Size
Here are the physical dimensions of the LCD:

![Size](https://i.imgur.com/6NaqdGY.png)

## SAIO Board Compatibility
This LCD and adapter is compatible with ALL versions on the SAIO with the following notes:

* V0.5E1 - LCD won't be super bright, need to solder a resistor to increase brightness
* V0.6C - LCD won't be super bright, need to solder a resistor to increase brightness
* NEXT VERSION - Solder jumper will enable brighter LCD

## Hardware Setup
### V0.5E1 and V0.6C
Solder the included resistor here:
![Solder resistor](https://i.imgur.com/K6q48uO.png)

Solder the included resistor ONTOP of the existing one. If you add solder to the RIGHT side of the resistor, and then with tweezers offer up the new resistor while melting the blob of solder, you can get one side to stick. Once stuck, solder the other side. THEN you can go back to the first side and add more solder to neaten it up :)

### V0.6C1
Solder the SOLDER JUMPER here:
![Solder jumper](https://i.imgur.com/wq4Q8wQ.png)

## Software Setup
This LCD isn't quite plug and play, the Arduino needs to be updated and also the Pi config.txt needs updating too.

1. Download the latest arduino code (clone [this](https://github.com/geebles/Super-AIO) and go to `source/SAIO_Arduino/SAIO_v2a`).
2. In the 'config.h' tab, remove the `//` in front of the line `//#define LCD640 //Custom 640x480 LCD support` so that it looks like `#define LCD640 //Custom 640x480 LCD support`. Also don't forget to do the same to the `HARDWARE` line above to make sure you have selected the right board type.
3. Click upload.
4. Burn the pre-made .img to an SD card
5. Insert SD card and edit `config.txt` with NOTEPAD++ (Do not use the normal 'notepad' application)
6. Uncomment (remove the `#`s) the 640x480 LCD section, and comment (add the `#`s) to the 320x240 section so that it looks like:
![Enable 640x480](https://i.imgur.com/ZtFb5vZ.png)
7. Plug in adapter and boot! Reverse step #6 to enable the 320x240 LCD

### Overscan settings
These settings are NOT PERFECT but get the job done.. add these values to the END of `/boot/config.txt`. Adjust the numbers depending on how it fits, the numbers below worked ok for me.

KNOWN CAVEAT: This _scales_ the image down to fit, so there is slight blurring.. for this reason it is not 'pixel perfect'. I am working on a better pixel perfect scaling but it isn't ready yet..

```
overscan_left=0
overscan_right=5
overscan_top=10
overscan_bottom=0
overscan_scale=1
```

## Building

### Prepare LCD
We need to make the biggest edge of the LCD as slim as possible, and we can modify the LCD itself and trim some of the WHITE plastic and also the METAL SHELL. Start by removing the outer metal shell. This is done by slowly unclipping the edge clips and levering out: 

![Remove metal](https://github.com/geebles/Super-AIO/raw/master/docs/IMAGES/SAIO/PRODUCTS/LCD_640x480/5.jpg)

Trim the top edges with a sharp knife VERY CAREFULLY. DO NOT CUT INTO THE BLACK STUFF AT ALL, IT WILL DAMAGE THE LCD.

![Trim 1](https://github.com/geebles/Super-AIO/raw/master/docs/IMAGES/SAIO/PRODUCTS/LCD_640x480/6.jpg)

More trimming:

![Trim 2](https://github.com/geebles/Super-AIO/raw/master/docs/IMAGES/SAIO/PRODUCTS/LCD_640x480/7.jpg)

These are the bits that we are specifically targeting, and the WHITE ONLY:

![Trim 3](https://github.com/geebles/Super-AIO/raw/master/docs/IMAGES/SAIO/PRODUCTS/LCD_640x480/8.jpg)

Trim the metal shell with a cutting disk. you could choose to not put the metal shell back on at all! It may lower the brightness as the inside metal is used for reflective gains:

![Trim metal](https://github.com/geebles/Super-AIO/raw/master/docs/IMAGES/SAIO/PRODUCTS/LCD_640x480/9.jpg)

### Fit LCD
Connect up the adapter. When it goes inside the case it will be folded as shown in the image below:

![Adapter placement](https://github.com/geebles/Super-AIO/raw/master/docs/IMAGES/SAIO/PRODUCTS/LCD_640x480/10.jpg)

It is a good idea to cover the back of the LCD and ALSO the adapter in kapton tape to prevent shorting.

If the trimmings have been done as per the previous steps, you should have a edge-less LCD viewing area as shown below:

NOTE: In this sample fitting I cut into the BLACK stuff when trimming the LCD.. as you can see on the RIGHT half of the LCD it is only showing every other pixel! You have been warned!

![Sample alignment](https://github.com/geebles/Super-AIO/raw/master/docs/IMAGES/SAIO/PRODUCTS/LCD_640x480/11.jpg)