# Troubleshooting
These steps are useful for troubleshooting issues. 99% of problems are to do with poor soldering and most can be solved by re-working the solder or un-shorting them.

## After the first step soldering (USB and SD), powering the board won't show any Raspberry Pi Zero activity (no green LED)

- De-solder the 3.3V jumper. 
- Double check the jumper has no contact between the two pads (use a voltmeter in continuity test mode).
- Flash a fresh raspbian image into a SD card but don't use SAIO image.
- Put the SD card on the Raspberry Pi's SD reader not in the SAIO's SD reader.
- Plug an HDMI cable to the Pi.
- Power the Pi with a micro USB cable **not the SAIO — BE CAREFUL !!!!** 
**WARNING : You MUST de-solder the 3.3V jumper before powering directly the Pi.**

Now, if the Pi act led is blinking (green light), then, your problem is the SD pads soldering.

Rework them by using a clean, very thin iron.
Push the hot iron into each hole and start making small circles without putting pressure on the sides and on the Pi (you can break the connection, caution is required). Start adding some fresh tin (use a tin that includes no clean flux) and slowly pull up the iron while feeding the hole. You should finish with a nice round domed solder point. 
Do this for the 6 holes.

Once done, try to boot the SD card from the SAIO but still with the official raspbian image, still with de-soldered 3.3V jumper, still with the HDMI plugged.

If it boots (you have the green LED on the Pi acting), then your problem is solved. If it's still not booting, then, rework again your soldering until it boots the way described just above.

Re-solder the 3.3V jumper, take off the HDMI, burn the SAIO image, power the SAIO and not the Pi with the micro USB cable. 
Once again, be careful, do not power the SAIO if the 3.3V jumper is not soldered.