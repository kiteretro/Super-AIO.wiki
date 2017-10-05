# HARDWARE

## Adding fan to SAIO without the Pi3 adapter

If for any reason you need to add a fan to your build, here is the how to.
>The ability of the SAIO to spin a fan has been moved to the Pi3 adapter but the circuitry is still on the board, only the components are missing.
The code provided in the SAIO's image contains all the necessary stuff to make the fan work.

- First of all, you need to buy a PFET IRLML6402 and a SMD 0402 resistor with a value between 10k and 100kOhm.
>![Pinouts](https://i.imgur.com/hN9S8Gil.jpg)

- Here is where you must solder those two components
>![Pinouts](https://i.imgur.com/EPnSSBIl.jpg)

- The same place on the board
>![Pinouts](https://i.imgur.com/bAMoHUDl.jpg)

- Blank test fitting the components to their place
>![Pinouts](https://i.imgur.com/hXPXtnLl.jpg)

- The components once soldered
>![Pinouts](https://i.imgur.com/xGiXpTyl.jpg)

- Power on the board, the fan should immediately spin, otherwise, rework your solders
>![Pinouts](https://i.imgur.com/UyKOmhol.jpg)


***
When you power on the device, until the startup script is loaded, the fan is spinning.
Then once the script is loaded, if the Pi's temperature is below the programmed temperature, it stops, otherwise, it continues to spin.

You can edit the saio-osd.py file to change the value.
`sudo nano /home/pi/Super-AIO/release/saio/saio-osd.py`

Find those lines 
`temperature_max = 60.0
temperature_threshold = 5.0
temperature_isover = False`

and change to match your needs. Leave the parameter isover untouched.

Once done, CTRL o to write Out the file, CTRL x to eXit the file. Reboot, and the new values will be used.

