# Switching display modes
Only one mode can be enabled at a time, and this is configured in the `config.txt` file.

Put SD into PC, open with NOTEPAD++ (don't use normal notepad) and remove the #'s from lines to 'uncomment' and add a # to lines to 'comment'. You only want one or the other modes, in the image below DPI is enabled:

![DPI Mode](http://i.imgur.com/Jz3JU4v.png)

This is how it will look like if you are using HDMI instead of DPI

`# uncomment if hdmi display is not detected and composite is being output`
`#hdmi_force_hotplug=1`

`# uncomment to force a specific HDMI mode (here we are forcing 800x480!)`
`#hdmi_group=2`

`#hdmi_mode=1`

`#hdmi_mode=87`

`#hdmi_cvt=800 480 60 6 0 0 0`

`#######################`

`#### DPI SETTINGS #####`

`#######################`

`# Enable DPI`

`#dtoverlay=dpi18`

`#overscan_left=3`

`#overscan_right=7`

`#overscan_top=3`

`#overscan_bottom=9`

`#enable_dpi_lcd=1`

`#display_default_lcd=1`

`#dpi_group=2`

`#dpi_mode=87`


`# Enable 320x240 custom display mode`

`#framebuffer_width=320`

`#framebuffer_height=240`

`#display_rotate=2`

`#dpi_output_format=24597 #rgb`


`#hdmi_timings=320 1 20 30 38 240 1 4 3 10 0 0 0 60 0 9600000 1`

`# Enable 640x480 custom display mode`

`# framebuffer_width=640`

`# framebuffer_height=480`

`# display_rotate=3`

`# dpi_output_format=287269 #bgr`

`# hdmi_timings=480 1 5 5 14 640 1 3 3 3 0 0 0 60 0 32000000 1`
