# Infrared
The Flipper Zero supports sending and receiving infrared signals.  From the main menu on the Flipper Zero, go to ``Infrared`` then choose ``Learn New Remote`` to create an .IR file or ``Saved Remotes`` to playback an .IR file.  If you don't have the original remote, you can also copy [existing .IR files](#resources) to the ``SD Card\infrared`` folder, for use in the Saved Remotes feature. 

## Protocols
The Flipper Zero registers infrared encoder/decoder protocol entries in ``lib\infrared\encoder_decoder\infrared.c``. 

|protocol|preamble|freq|pulse length|maximum address|maximum command|
|-|-|-|-|-|-|
|Samsung32|4500/4500| | | 8-bits (FF 00 00 00)| 8-bits (FF 00 00 00)|
|Kaseikyo|3360/1650 | | |26-bits (FF FF FF 03)|10-bits (FF 03 00 00)|
|NEC|9000/4500      | | | 8-bits (FF 00 00 00)| 8-bits (FF 00 00 00)|
|NECext|9000/4500   | | |16-bits (FF FF 00 00)|16-bits (FF FF 00 00)|
|NEC42|9000/4500    | | |13-bits (FF 1F 00 00)| 8-bits (FF 00 00 00)|
|NEC42ext|9000/4500 | | |26-bits (FF FF FF 03)|16-bits (FF FF 00 00)|
|RC5|none   |36kHz|888uS| 5-bits (1F 00 00 00)| 6-bits (3F 00 00 00)|
|RC5X|none  |36kHz|888uS| 5-bits (1F 00 00 00)| 7-bits (7F 00 00 00)|
|RC6|2666/889       | | | 8-bits (FF 00 00 00)| 8-bits (FF 00 00 00)|
|RCA|4000/4000      | | | 4-bits (0F 00 00 00)| 8-bits (FF 00 00 00)|
|SIRC|2400/600|  40kHz| | 5-bits (1F 00 00 00)| 7-bits (7F 00 00 00)|
|SIRC15|2400/600|40kHz| | 8-bits (FF 00 00 00)| 7-bits (7F 00 00 00)|
|SIRC20|2400/600|40kHz| |13-bits (FF 1F 00 00)| 7-bits (7F 00 00 00)|

## .IR File
You can create a demo.ir file and place it in ``SD Card\infrared`` folder to have it show up as a Saved Remote.  The .ir file can have multiple buttons, with a mix of protocols (and even raw entries).  Below is an example with three buttons:

```c
Filetype: IR signals file
Version: 1
#
# Example remote with 3 buttons.
# Power - Toggles power on TV.
# Mute - Toggles sound on TV.
# Fan_pwr - Toggles power on fan.
#
name: Power
type: parsed
protocol: Samsung32
address: 07 00 00 00
command: 02 00 00 00
# 
name: Mute
type: parsed
protocol: Samsung32
address: 07 00 00 00
command: 0F 00 00 00
#
name: Fan_pwr
type: raw
frequency: 38000
duty_cycle: 0.50000
data: 2100 700 700 700 700 700 700 1400 700 1400 700 700 700 700 700 700 700 700 700 700 700 700 700 700 700 700 700 700 700 1400 700 700 700 89600 2100 700 700 700 700 700 700 1400 700 1400 700 700 700 700 700 700 700 700 700 700 700 700 700 700 700 700 700 700 700 1400 700 700 700
```

### Comments 
- Start the line with a ``#`` character for comments.  You should put an empty comment between buttons, so it is easier to read.

### Fields (for type: parsed)
For **type: parsed** entry, the fields are as follows...
- The ``name`` field is the name of the button to show for the remote.  The remote only shows the first part of the name, so keep it small.
- The ``type`` field is ``parsed`` for a known protocol.  (It will be ``raw`` for unknown protocol.)
- The ``protocol`` field is the name of the protocol.
- The ``address`` field is a 4-byte value. The value ranges from ``00 00 00 00`` to whatever maximum is supported by the protocol.
- The ``command`` field is a 4-byte value. The value ranges from ``00 00 00 00`` to whatever maximum is supported by the protocol.

If the ``address`` or ``command`` is larger than the maximum value, an error will be logged and the parser will quit processing the file.

```
1173129 [I][InfraredRemote] load file: '/any/infrared/demo-bad1.ir'
1197599 [E][InfraredSignal] Command is out of range (mask 0x000000FF): 0x54241202
1173129 [I][InfraredRemote] load file: '/any/infrared/demo-bad2.ir'
1197599 [E][InfraredSignal] Address is out of range (mask 0x000000FF): 0x44332207
```

### Fields (for type: raw)
For **type: raw** entry, the fields are as follows...
- The ``name`` field is the name of the button to show for the remote.  The remote only shows the first part of the name, so keep it small.
- The ``type`` field is ``raw`` for an unknown protocol.  (It will be ``parsed`` for known protocols.)
- The ``frequency`` field is the frequency that the LED is pulsing when sending a signal.  This is typically 38000, but also 36000 and 40000 are fairly common values.
- The ``duty_cycle`` is the percentage of time (0 = 0%, 1.0 = 100%) the light is on during the pulse.  This is typically 0.33, but 0.25 and 0.4 are common values. 
- The ``data`` is a series of positive microsecond values.  The first number is ON, second is OFF, third is ON, etc.

## Fuzzing
Often a device will use only one address value.  You can try learning a few buttons on the remote, then create an .IR file using the same address but different command values.  Be sure to limit the command values from 0 to the maximum allowed value.  For devices like TVs, you may discover additional IR commands; such as jumping direct to a particular source, powering off the device (without powering on), etc.  Some devices may only react to certain input when you are in a particular mode (for example, CH+ on a TV might not do anything while you are in HDMI1 source instead of watching TV channels).  

Some devices are composite devices, like a TV in a hotel, and may have one set for the TV: Power, Vol, etc. and another set for STB (set-top box): Ch+, Ch-, D-Pad, etc.  In that case, looking at the TV power signal, you might be able to determine the signal to switch the **Input**.

**Warning:** Only perform fuzz testing on devices you have permission to test.  It's possible that some TVs don't default back to the proper input when power cycled.


## Resources
A good resource with a lot of Flipper Zero IR files is [Flipper-IRDB](https://github.com/UberGuidoZ/Flipper-IRDB)

