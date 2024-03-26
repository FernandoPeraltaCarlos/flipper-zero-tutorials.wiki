# JavaScript
## Overview
The latest version of firmware now supports running JavaScript applications, using [mjs](https://github.com/cesanta/mjs). This version of JavaScript has some [restrictions](https://github.com/cesanta/mjs?tab=readme-ov-file#restrictions). Scripts are typically saved to the `SD Card/apps/Scripts` folder. You launch JS files by starting at the Main Menu on the Flipper Zero and selecting `Apps`/`Scripts`/_name_.js file. 

Just like JavaScript in the browser, Flipper JS has different levels of support depending on which firmware you are running on.  😭  The implemented modules vary by firmware, so check your firmware's applications/system/js_app/modules folder to see what features are supported.

## Differences
As of 3/26/2024 the differences are as follows:
|Feature|Description|OFW|Momentum|Unleashed|RogueMaster|Xtreme|
|-|-|-|-|-|-|-|
|[badusb](#badusb)|Send keystrokes|missing: quit, altPrint, altPrintLn, num0-num9|||||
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