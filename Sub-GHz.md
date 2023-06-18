# ** Page under development
This page is currently under development.

# Introduction
Flipper Zero can receive and transmit radio frequencies in the range of 300-348, 387-464, 779-928 MHz with its built-in CC1101 module.  Some firmware also allow connecting an external CC1101 module, which can end up adding extended range (but typically cannot handle higher data rates).  Sub-GHz feature can read, save, and emulate remote controls that operate in the 300-928MHz range (below 1000MHz or 1GHz). These controls are used for interaction with gates, barriers, radio locks, remote control switches, wireless doorbells, smart lights, and more. This feature will not work for remote controls that use Infrared or for remote controls that use Bluetooth, BLE, 2.4GHz, etc.  Flipper Zero can help you to learn if your security is compromised and susceptible to replay attacks.

# Sub-GHz concepts
## Frequency
Different devices broadcast their signal on different frequencies.  Similar to how you may listen to 101.5MHz FM on the radio for one station and 102.3MHz FM for a different station.  The frequency that you set in the Flipper Zero is the carrier frequency.  The lowest supported frequency is 300MHz and the highest is 928MHz.  The Sub-GHz application uses the CC1101 where it is tuned to a specific frequency and modulation.  This is different than an SDR where you are able to pick up a range of frequency spectrum at the same time (the Flipper can quickly hop between a small set of frequencies or range of spectrum, but it's typically milliseconds per frequency before the change).

Most devices you find in the United States will be FCC certified and will display the FCC identifier on the device.  You can go to FCCID.io to lookup the device and typically will find the frequency information, along with other information that may help you better understand your device.

## Hopping
Hopping is the act of bouncing between a small set of frequencies looking for a signal instead of just listening to one frequency.  The larger the list, the more chance there is that you miss part of a signal while listening on a different frequency.

## Modulation
The CC1101 supports OOK, ASK, 2FSK, GFSK, 4FSK & MSK.  The Flipper Zero Sub-GHz application uses the CC1101 in async mode which only OOK, ASK, 2FSK and GFSK.  OOK and ASK are called "AM" where the amplitude of the carrier frequency is altered.  OOK (On-Off-Keying) the signal is either present or not. ASK (Amplitude Shift Keying) the signal is either low amplitude or large amplitude.  2FSK and GFSK are called "FM" where the signal is either lower than the carrier frequency or higher than the carrier frequency.  In GFSK, instead of the signal instantly jumping from one frequency to another, it quickly slides over to the other frequency.

NOTE: In the Flipper Zero the "Modulation" setting is actually picking a CC1101 preset configuration, which includes attributes like modulation, bandwidth, deviation, data rate, ASK db delta, etc. 

## Bandwidth
