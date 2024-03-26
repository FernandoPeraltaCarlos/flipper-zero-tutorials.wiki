# JavaScript
## Overview
The latest version of firmware now supports running JavaScript applications, using [mjs](https://github.com/cesanta/mjs). This version of JavaScript has some [restrictions](https://github.com/cesanta/mjs?tab=readme-ov-file#restrictions). Scripts are typically saved to the `SD Card/apps/Scripts` folder. You launch JS files by starting at the Main Menu on the Flipper Zero and selecting `Apps`/`Scripts`/_name_.js file. 

Just like JavaScript in the browser, Flipper JS has different levels of support depending on which firmware you are running on.  😭  The implemented modules vary by firmware, so check your firmware's applications/system/js_app/modules folder to see what features are supported.

## Differences
As of 3/26/2024 the differences are as follows:
|Feature|Description|OFW|Momentum|Unleashed|RogueMaster|Xtreme|
|-|-|-|-|-|-|-|
|badusb|Send keystrokes|missing: quit, altPrint, altPrintLn, num0-num9|||||
|blebeacon|Send BLE events|not implemented|||||
|dialog|Show dialog|missing feature: add_illegal_symbols|missing feature: add_illegal_symbols||||
|flipper|Device info||||||
|gpio|Input/Output|not implemented|||||
|keyboard|Text and Byte input|not implmented|missing feature: add_illegal_symbols||||
|math|Math functions|not implemented|||||
|notification|LED sequences||||||
|serial|Serial port|missing: end, readAny|||||
|storage|SD Card|not implemented|missing: append|not implemented|missing: append||
|submenu|Submenu|not implemented|||||
|textbox|Textbox|not implemented|||||
|subghz|Sub-GHz Radio|not implemented|||||
|usbdisk|USB Image|not implemented|||||
