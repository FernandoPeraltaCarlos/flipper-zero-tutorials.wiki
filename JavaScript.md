# JavaScript
## Overview
The latest version of firmware now supports running JavaScript applications, using [mjs](https://github.com/cesanta/mjs). This version of JavaScript has some [restrictions](https://github.com/cesanta/mjs?tab=readme-ov-file#restrictions). Scripts are typically saved to the `SD Card/apps/Scripts` folder. You launch JS files by starting at the Main Menu on the Flipper Zero and selecting `Apps`/`Scripts`/_name_.js file. 

Just like JavaScript in the browser, Flipper JS has different levels of support depending on which firmware you are running on.  😭  The implemented modules vary by firmware, so check your firmware's applications/system/js_app/modules folder to see what features are supported.

## Differences
As of 3/26/2024 the differences are as follows:
|Feature|Description|OFW|Momentum|Unleashed|RogueMaster|Xtreme|
|-|-|-|-|-|-|-|
|[badusb](#badusb)|Send keystrokes|missing: [quit](#badusb-quit), altPrint, altPrintLn, num0-num9|||||
|[blebeacon](#blebeacon)|Send BLE events|not implemented|||||
|[dialog](#dialog)|Show dialog|missing feature: add_illegal_symbols|missing feature: add_illegal_symbols||||
|[flipper](#flipper)|Device info||||||
|[gpio](#gpio)|Input/Output|not implemented|||||
|[keyboard](#keyboard)|Text and Byte input|not implemented|missing feature: add_illegal_symbols||||
|[math](#math)|Math functions|not implemented|||||
|[notification](#notification)|LED sequences||||||
|[serial](#serial)|Serial port|missing: end, readAny|||||
|[storage](#storage)|SD Card|not implemented|missing: append|not implemented|missing: append||
|[submenu](#submenu)|Submenu|not implemented|||||
|[textbox](#textbox)|Textbox|not implemented|||||
|[subghz](#subghz)|Sub-GHz Radio|not implemented|||||
|[usbdisk](#usbdisk)|USB Image|not implemented|||||

## badusb
```js
let badusb = require("badusb");
```

badusb is used to simulate an HID device, sending various keystrokes to the attached computer.

### badusb-setup
The `setup` function takes an configuration object with the vendor id (`vid`), the product id (`pid`), the manufacturer name (`mfr_name`) and the product name (`prod_name`).  This function will change the USB port from the typical Flipper port into a device with the specified vid/pid, acting as a USB keyboard.  When you are done using the bad usb, you should call [quit](#badusb-quit).  You cannot call this method a second time without first calling `quit`.

```js
badusb.setup({ vid: 0xAAAA, pid: 0xBBBB, mfr_name: "Flipper", prod_name: "Zero" });
```

### badusb-quit
The quit function will change the USB port back to the typical Flipper port.  This will also happen when the script exits.

```js
badusb.quit();
```

### badusb-is-connected
The isConnected function will return true if the Flipper Zero is connected to a computer.

```js
let connected = badusb.isConnected();
```

### badusb-press
The press function will press and release a key combination.

```js
badusb.press("CTRL", "c");
```

#### badusb keys
```js
    {"CTRL", KEY_MOD_LEFT_CTRL},
    {"SHIFT", KEY_MOD_LEFT_SHIFT},
    {"ALT", KEY_MOD_LEFT_ALT},
    {"GUI", KEY_MOD_LEFT_GUI},

    {"DOWN", HID_KEYBOARD_DOWN_ARROW},
    {"LEFT", HID_KEYBOARD_LEFT_ARROW},
    {"RIGHT", HID_KEYBOARD_RIGHT_ARROW},
    {"UP", HID_KEYBOARD_UP_ARROW},

    {"ENTER", HID_KEYBOARD_RETURN},
    {"PAUSE", HID_KEYBOARD_PAUSE},
    {"CAPSLOCK", HID_KEYBOARD_CAPS_LOCK},
    {"DELETE", HID_KEYBOARD_DELETE_FORWARD},
    {"BACKSPACE", HID_KEYBOARD_DELETE},
    {"END", HID_KEYBOARD_END},
    {"ESC", HID_KEYBOARD_ESCAPE},
    {"HOME", HID_KEYBOARD_HOME},
    {"INSERT", HID_KEYBOARD_INSERT},
    {"NUMLOCK", HID_KEYPAD_NUMLOCK},
    {"PAGEUP", HID_KEYBOARD_PAGE_UP},
    {"PAGEDOWN", HID_KEYBOARD_PAGE_DOWN},
    {"PRINTSCREEN", HID_KEYBOARD_PRINT_SCREEN},
    {"SCROLLLOCK", HID_KEYBOARD_SCROLL_LOCK},
    {"SPACE", HID_KEYBOARD_SPACEBAR},
    {"TAB", HID_KEYBOARD_TAB},
    {"MENU", HID_KEYBOARD_APPLICATION},

    {"F1", HID_KEYBOARD_F1},
    {"F2", HID_KEYBOARD_F2},
    {"F3", HID_KEYBOARD_F3},
    {"F4", HID_KEYBOARD_F4},
    {"F5", HID_KEYBOARD_F5},
    {"F6", HID_KEYBOARD_F6},
    {"F7", HID_KEYBOARD_F7},
    {"F8", HID_KEYBOARD_F8},
    {"F9", HID_KEYBOARD_F9},
    {"F10", HID_KEYBOARD_F10},
    {"F11", HID_KEYBOARD_F11},
    {"F12", HID_KEYBOARD_F12},
    {"F13", HID_KEYBOARD_F13},
    {"F14", HID_KEYBOARD_F14},
    {"F15", HID_KEYBOARD_F15},
    {"F16", HID_KEYBOARD_F16},
    {"F17", HID_KEYBOARD_F17},
    {"F18", HID_KEYBOARD_F18},
    {"F19", HID_KEYBOARD_F19},
    {"F20", HID_KEYBOARD_F20},
    {"F21", HID_KEYBOARD_F21},
    {"F22", HID_KEYBOARD_F22},
    {"F23", HID_KEYBOARD_F23},
    {"F24", HID_KEYBOARD_F24},

    {"NUM0", HID_KEYPAD_0}, // Not in OFW as of 3/26/2024
    {"NUM1", HID_KEYPAD_1}, // Not in OFW as of 3/26/2024
    {"NUM2", HID_KEYPAD_2}, // Not in OFW as of 3/26/2024
    {"NUM3", HID_KEYPAD_3}, // Not in OFW as of 3/26/2024
    {"NUM4", HID_KEYPAD_4}, // Not in OFW as of 3/26/2024
    {"NUM5", HID_KEYPAD_5}, // Not in OFW as of 3/26/2024
    {"NUM6", HID_KEYPAD_6}, // Not in OFW as of 3/26/2024
    {"NUM7", HID_KEYPAD_7}, // Not in OFW as of 3/26/2024
    {"NUM8", HID_KEYPAD_8}, // Not in OFW as of 3/26/2024
    {"NUM9", HID_KEYPAD_9}, // Not in OFW as of 3/26/2024
```

## blebeacon
## dialog
## flipper
## gpio
## keyboard
## math
## notification
## serial
## storage
## submenu
## textbox
## subghz
## usbdisk