# Build steps specific to SAIO v0.6c for Pi Zero
This page details the steps IN ADDITION to the 'common' steps that are specific to the v0.6C board. This board is quite different to the previous version in terms of attaching the Pi. Long gone are the SMD solder pads for the GPIO connector and a new method using through hole pins is used.

The through hole pins cannot be used in a standard way, because the Pi must be flush to the SAIO board (for the USB and SD pads to connect, as these are the only SMD mounted parts of the Pi).

## General build overview
* Solder and test board (this page)
* Solder back board and power switch
* Prepare front half (button holes, LCD cutout, USB power)
* Prepare back half (back buttons, power switch, mode button, battery bay)
* Test fit and close!

## 