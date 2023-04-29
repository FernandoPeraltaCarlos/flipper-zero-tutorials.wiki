The most basic UI application uses a ViewPort object.  In this case, the GUI will invoke your callback for Draw and Input.  Orientation is handled for you, mapping the screen canvas and directional pad.  Your code can enable/disable rendering.  



TODO: RESEARCH: There is a get/set width/height.  applications\services\gui\gui.c seems to default width to 8 and doesn't seem to use height?  Also, seems to be used only for viewports the status bar?  
TODO: RESEARCH: I have only used GuiLayerFullscreen (passing to gui_add_view_port). Need to try  GuiLayerWindow, GuiLayerStatusBarLeft, GuiLayerStatusBarRight.
TODO: RESEARCH: I have only used default ViewPort orientation. Need to try ViewPortOrientationHorizontalFlip, ViewPortOrientationVertical, and ViewPortOrientationVerticalFlip.