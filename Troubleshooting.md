# Troubleshooting
These steps are useful for troubleshooting issues. 99% of problems are to do with poor soldering and most can be solved by re-working the solder or un-shorting them.

## LCD colours are weird or don't display at all
If you are having LCD issues, then FIRST make sure that your Pi is actually booting. The green LED on the Pi itself should flash rapidly (indicates SD activity). Also make sure you have set the mode to HDMI and FLASHER.

An LCD issue is either a soldering issue, or a ribbon cable seating issue. Make sure it is seated fully (you won't be able to see the metal contacts when it is fully inserted) then, check the following image:

![Pinouts](http://i.imgur.com/7w2X7O2.png)

The PINK ones are the most important, if you have done these then the screen will show you 'something' .. when the TESTER image loads up, the TOP 3 COLOUR BARS should show RED, GREEN, and BLUE .. if any of them don't look like a smooth transition, then that is the colour area that needs fixing! You can see the image above for which pin does which colour, and re-work those.

The PINK pins above are expanded in more detail in the following image. This image shows the mapping of Pi Pin to the LCD pin. Using a multimeter or a piece of wire you can check if the PI SIDE of the connector is connected to the LCD SIDE on the LCD CONNECTOR (probing the LCD side to the LCD connector not particularly useful even though it's physically easier to do. This also isn't foolproof because the pin may not actually be soldered correctly to the Pi yet still shows connection..):

![Pinouts linking](https://i.imgur.com/7Az4uGl.png)

## Freezing on boot or doesn't boot properly
This is most likely a bad connection on either of these two pins:

![Power related pins](http://i.imgur.com/epP7jrB.png)

Additional things to check are the LED 'PI_STS' (green) will be ON when the Pi is on, and the LED 'RUN' (blue) will be ON when the power switch is on. As long as those LEDs are working and you have confirmed solder is ok it should work correctly.

## Testing USB on a PC
On the top side of the board there is a 4pin connector called 'PIUSB'. This is the USB HUB INPUT connector, and if you have soldered your Pi to the board it will now connect the USB HUB to the Pi.. before you solder the Pi, what you can do is solder a 4pin connector to a MALE USB PLUG and plug it in to your PC. When the SAIO power switch is ON, your PC will detect a USB HUB + Arduino + USB AUDIO + USB WIFI. It means you can test everything out with your PC before soldering (FYI this is how USB is tested on boards before shipping).

![SAIO USB PORT](http://i.imgur.com/FHcfJwH.jpg)