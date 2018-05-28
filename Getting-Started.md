# Starting your build
This page will give an overview of steps and tools to start you out.

_WARNING: This guide is for reference only. It does not guarantee success. Proceed at your own risk, and if in doubt contact someone with experience. This guide and author do not accept responsibility for damage or injury caused. This is a DIY project and will most likely take longer than a weekend. Do not rush it, take it slowly, and ask questions._

This guide will help you in building your own raspberry pi system using a SUPER AIO board! This guide is technically more of a build log, however it will point out a number of hints and tips to make your build go smoothly! There is no guarantee of success, this is a DIY electronics project and things can and will go wrong. Use common sense and work out why you are doing things (or being told to do something) in a certain way, as there is always a logical reason.
The guide will be broken down into a number of sections. It is important that you read through everything before undertaking any work, because it is always good to know what the next step is to hopefully prevent modifications that later on aren't compatible (e.g. "I don't need this part, I'll just throw it away.." followed by a step requiring said part!). It's your project, make all the decisions yourself. Use this guide as inspiration and for tips.

## Hardware get
The following list details all the parts used in this guide:
* Kite’s SUPER AIO board.
  * This includes the LCD, back board, cables, USB port, tactile button, power switch, LEDs.
* Plastic console case including screws and power switch plastic.
* Additional X Y buttons for case.
* Additional button membranes for case (the rubber bits).
* Button wells.
  * 3D printed or from SNES controller.
* Back buttons.
* 2000-3000mAh LiPo battery.
* 30/32mm speaker 4 or 8 ohm (thinner the better).
* Pi Zero.
* Micro SD card (8GB or larger).
* Screen surround.
* (optional) Micro magnets (3x1mm).
* (optional) M2 Bolt (~20mm) + Nuts (2x).

## Tools Required
The following list details all the tools used in this guide:
* Adjustable temperature soldering iron.
* Quality solder.
  * 63/37 or 60/40 with flux.
* Flux pen.
* Rotary cutting tool with cutting disk.
* Hot glue gun.
* Scalpel.
* Utility knife (e.g. Stanley knife).
* Needle nosed tweezers.
* Needle nosed pliers + flat pliers.
* Sandpaper.
* Assorted small files.
* Small magnetic screwdriver.
* Step drill bit (3-12mm). MUST contain an ‘11mm’ layer.
* Conductive fabric tape.
* Kapton tape.
* Kapton tape.
* Kapton tape.
* Kapton tape.

Seriously, the kapton tape is a requirement! Without it you risk bridging the USB pads and that will be hard to fix!

## Software Required
The following software is required to complete this project:
* RetroPie image (pre-made image available here: https://github.com/geebles/Super-AIO/releases) 
* Win32DiskImager (to burn the .img to the SD card)
* PuTTY (to ssh into the Pi)

## Skills Required
The following skills will prove very useful for completing this project, so either practice them yourself (e.g. soldering on a breadboard to gain soldering practice) or make friends with the right people!

* Soldering
  * The key to success is an adjustable temp iron and good solder. From experience any solder from a generic hardware shop will lead to disappointment. See tools list above for recommendations. There isn’t too much soldering required here, but it can be tricky. USE HIGH QUALITY SOLDER NOT FROM A SHOP!! Solder makes all the difference. Use an adjustable temp iron. 250-270 degrees C is my ideal, do not go any higher.

* Cutting and carving
  * The plastic cases are very soft, and using a sharp knife to ‘carve’ or ‘plane’ the plastic smooth or to shape makes for a much better finish (a rotary cutting tool will melt everything, but is useful for removing big chunks, and files/sanding will leave a rough finish).
  * You need to be VERY careful if you are new to this, blades are sharp and if used with force they can slip and really hurt you.
* Gluing
  * Handling hot glue is an art, in this guide we will glue on the mounting posts. Getting a solid hold is key to keeping everything together! Tips are given during this step in the guide.

## Build Steps Overview
The following steps are a generalised overview on the steps required and their approximate order. You can do them in whatever order you like but it is key to stress on testing often, especially with the electronic components! You don’t want to have it all closed up and then it not turn on.. so test test test!

1. Test electronics:
    * Solder mode button and switch to 4pin cable.
    * Solder USB port to back board.
    * Solder Pi Zero to main board.
    * Test Pi booting/Buttons/Audio/WiFi/etc.
    * Solder LEDs.
2. Prepare front half of case:
    * Drill button holes.
    * Glue button wells.
    * Drill LED holes and fill with glue.
    * Cut USB port hole.
    * Fit speaker.
    * Cut LCD hole.
      * Cut posts as low as possible. 
      * Cut out approx. screen area.
      * Use knife to trim and neaten up screen area.
    * Fit LCD:
      * Tack screen in place (don’t glue too much just yet!).
3. Test electronics:
    * Test fit main board in to front half of case.
    * Test all electronics again.
4. Finish front half of case:
    * Glue mounting posts.
      * Check for fitment on EVERY post, one by one.
    * Glue screen firmly.
5. Prepare back half of case:
    * Cut out battery bay.
    * Cut out L and R button holes.
    * Fit power switch.
    * Fit mode button.
    * Fit back board.
    * Test fitment of front half of case.
6. Prepare battery bay door (optional):
    * Cut tab.
    * Glue magnets.
7. Finalise:
    * Test fit battery placement.
    * Plan wire placement.
    * Slowly close case.
    * Test all functionality.
    * Stick screen border.
    * Screw case closed.

The table of contents at the start of this document contains more detail on the actual order of steps. The above list has been simplified.