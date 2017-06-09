# TESTER mode
The pre-made images contain the ability to self test a number of features. These include LCD colours/soldering, safe shutdown, and USB devices.

## Enabling TESTER mode
1. Download the latest .zip for your board of choice from here https://github.com/geebles/Super-AIO/releases ALWAYS USE THE LATEST (top of the page)
2. Unzip, and using win32DiskImager to write it to SD
3. Open the SD and edit 'config-saio.txt' with "NOTEPAD++" (NOT the normal notepad)
4. Un-comment the 'TESTER' line, and the comment the 'NORMAL' line with a #
5. Place SD in pi, power on, you're now in tester mode.. NOTE that in tester mode, the power switch will NOT power the Pi off! Instead it shows on the screen 'GPIO SHDN [ ON ]' (or [ OFF ]) to tell you what the Pi sees (ON = stay on, OFF = do a shutdown) .. you can slide the switch OFF and then press the mode button to kill it.
6. When testing done, follow step 4 and just to it the other way round