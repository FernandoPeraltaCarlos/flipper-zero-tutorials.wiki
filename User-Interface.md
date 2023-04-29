The Flipper Zero user interface is composed of a LCD monochrome display (128x64) and a directional pad (Up/Down/Left/Right/Ok) with Back button.  There are lots of other ways for the Flipper Zero to get input and provide output (GPIO, Sub 1-GHz, IR, USB-C, Micro SD, RFID NFC, RFID 125KHz, iButton, vibration, LED, timers, etc.) but those will all be covered in different sections of this wiki.

For this section of the wiki, User Interface, is focused on rendering and d-pad input.

# ViewPort
The most basic UI application uses a ViewPort object.  In this case, the GUI will invoke your callback for Draw and Input.  Orientation is handled for you, mapping the screen canvas and directional pad.  Your code can enable/disable rendering.  

## Key concepts
Import the gui header file, which will import view_port, canvas. NOTE: This will also end up importing input/input.h, furi_hal_resources.h, furi.h and a few other headers.
```c
#include <gui/gui.h>
```

Define a callback function to get invoked for drawing.  You can name the function anything. In this example, we use "my_draw_callback".  Typically, your callback will render on the [Canvas](#canvas).
```c
static void my_draw_callback(Canvas* canvas, void* context) {
  // TODO: If we need the context, cast the context to the correct type.
  // TODO: Render something on the canvas.
}
```

Define a callback function to get invoked for input.  You can name the function anything.  In this example, we use "my_input_callback".  Typically, your callback will _put messages in the [MessageQueue](https://github.com/jamisonderek/flipper-zero-tutorials/wiki/Message-Queue) to be processed by your application.
```c
static void my_input_callback(InputEvent* input_event, void* context) {
  // TODO: queue an input event 
}
```

Allocate the ViewPort using the view_port_alloc method.
```c
ViewPort* view_port = view_port_alloc();
```

Register our draw callback.
```c
view_port_draw_callback_set(view_port, my_draw_callback, my_context);
```

Register our input callback.
```c
view_port_input_callback_set(view_port, my_input_callback, my_context);
```

Get a reference to the Gui and add the viewport.
```c
Gui* gui = furi_record_open(RECORD_GUI);
gui_add_view_port(gui, view_port, GuiLayerFullscreen);
```

When your application is done, you should disable the viewport and free the resources you allocated.
```c
view_port_enabled_set(view_port, false);
gui_remove_view_port(gui, view_port);
furi_record_close(RECORD_GUI);
view_port_free(view_port);
```

## Sample
- [Viewport example app](https://github.com/jamisonderek/flipper-zero-tutorials/tree/main/plugins/basic) shows a basic application that uses ViewPort for its UI.

## TODO
- TODO: RESEARCH: There is a get/set width/height.  applications\services\gui\gui.c seems to default width to 8 and doesn't seem to use height?  Also, seems to be used only for viewports the status bar?  
- TODO: RESEARCH: I have only used GuiLayerFullscreen (passing to gui_add_view_port). Need to try  GuiLayerWindow, GuiLayerStatusBarLeft, GuiLayerStatusBarRight.
- TODO: RESEARCH: I have only used default ViewPort orientation. Need to try ViewPortOrientationHorizontalFlip, ViewPortOrientationVertical, and ViewPortOrientationVerticalFlip.

# Canvas
The Canvas is an object for drawing on the LCD monochrome display (128x64).  Depending on the orientation, the display may be a 64x128.  Methods are exposed to get the canvas_width and canvas_height of a canvas.  Typically, your drawing callback is invoked with a Canvas object that you can use to draw on.

## Key concepts
You can clear the canvas buffer.
```c
canvas_clear(canvas)
```

You can set the color.  The choices are ColorWhite, ColorBlack and ColorXOR.  If you use XOR then drawing will invert the existing pixels state (Black->White, White->Black).
```c
canvas_set_color(canvas, ColorWhite);
```

You can set the font.  The choices are FontPrimary, FontSecondary, FontKeyboard and FontBigNumbers.
```c
canvas_set_font(canvas, FontPrimary);
```