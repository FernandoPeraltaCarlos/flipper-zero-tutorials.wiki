# Easy way (buy the wifi-devboard)
You can purchase a [wifi-devboard](https://shop.flipperzero.one/collections/flipper-zero-accessories/products/wifi-devboard) from shop.flipperzero.one for $29 USD.  The devboard comes preinstalled with the BlackMagic firmware, which exposes the devboard as a WIFI access point and also a pair of serial ports for debugging the Flipper Zero.  Plug the board into the top of your Flipper and you are ready to go!

# DIY way (bring your own ESP32-S2)
## Flash the software
If you already have an ESP32-S2, you can use [FZ Marauder Flasher](https://github.com/SkeletonMan03/FZEasyMarauderFlash) to flash the Blackmagic firmware.  For Windows users there is a [second technique](https://github.com/UberGuidoZ/Flipper/tree/main/Wifi_DevBoard/FZ_Marauder_Flasher) available as well.

If you are wanting something custom, you can [build your own firmware](https://github.com/flipperdevices/blackmagic-esp32-s2) and use idf.py to flash your ESP32.  The project seems fairly complex, but I haven't looked into it in detail yet.

I haven't looked into other devices besides the ESP32-S2 for running [Blackmagic](https://black-magic.org/) to debug the Flipper Zero.


## Connect the wires
For Blackmagic to debug the Flipper Zero, there are 4 pins that are used.  Pin 9 (3V3) on the Flipper goes to 3v3 on the ESP32-S2 (this is optional if you are going to be plugging the board into your USB port, since it will get power from there).  Pin 10 (SWC) on the Flipper goes to GPIO1 on the ESP32-S2 (on my board this is marked "1").  Pin 11 (GND) on the Flipper goes to GND on the ESP32-S2 (on my board this is marked "G").  Pin 12 (SIO) on the Flipper goes to GPIO2 on the ESP32-S2 (on my board this is marked "2").

# Connect your dev box to the Flipper
## WIFI
If you are using Blackmagic WIFI, then it will expose an access point with an SSID named "blackmagic" and a password of "iamwitcher".  You can connect to the access point and then "blackmagic.local" should show up (at address [192.168.4.1](http://192.168.4.1)).  The debugger is running on port 2345.  Port 80 is a management UI where you can change your SSID/password and also switch from an AP to an STA.

NOTE: Once you switch to an STA, I'm not clear how you would switch back to an AP, if the device failed to connect to the STA?

## USB/Serial
If you are using Blackmagic USB, then plug the USB cable into your computer and two serial ports should appear.  The first port is used for debugging.  (I think the second port may be for logging, but I haven't tried yet.)

