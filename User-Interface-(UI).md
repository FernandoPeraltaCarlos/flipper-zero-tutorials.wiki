The Flipper Zero user interface is composed of a LCD monochrome display (128x64) and a directional pad (Up/Down/Left/Right/Ok) with Back button.  There are lots of other ways for the Flipper Zero to get input and provide output (GPIO, Sub 1-GHz, IR, USB-C, Micro SD, RFID NFC, RFID 125KHz, iButton, vibration, LED, timers, etc.) but those will all be covered in different sections of this wiki.

For this section of the wiki, User Interface, is focused on rendering and d-pad input.

# ViewPort
The most basic UI application uses a ViewPort object.  In this case, the GUI will invoke your callback for Draw and Input.  Orientation is handled for you, mapping the screen canvas and directional pad.  Your code can enable/disable rendering.  


## TODO
- TODO: RESEARCH: There is a get/set width/height.  applications\services\gui\gui.c seems to default width to 8 and doesn't seem to use height?  Also, seems to be used only for viewports the status bar?  
- TODO: RESEARCH: I have only used GuiLayerFullscreen (passing to gui_add_view_port). Need to try  GuiLayerWindow, GuiLayerStatusBarLeft, GuiLayerStatusBarRight.
- TODO: RESEARCH: I have only used default ViewPort orientation. Need to try ViewPortOrientationHorizontalFlip, ViewPortOrientationVertical, and ViewPortOrientationVerticalFlip.