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

NOTE: In the Flipper Zero the "Modulation" setting is actually picking a CC1101 preset configuration, which includes attributes like modulation, deviation, bandwidth, data rate, ASK decision boundary, AGC settings, etc. 

## Deviation
For FM signals, like 2FSK, the signal is not sent on the carrier frequency, but instead is some distance above/below that frequency.  For 2FSK, this distance is the deviation.  Having the proper deviation is almost as important as getting the correct frequency for an FM device, especially when trying to retransmit the signal (as the receiver may be finely tuned to the two frequencies it expects the transmitter to use).  

NOTE: For other modulations used by the CC1101, like 4FSK, the signal may be +-1/3 of the deviation as well.

## Bandwidth
Bandwidth concept in Sub-GHz refers to receiving (RX) a signal.  This applies a filter on the signal that the CC1101 can receive.  For example, a 650KHz bandwidth will have a range of 650KHz (650KHz/2 = 325KHz), where it will only pick up signals +- 325KHz of the carrier frequency.  For AM, all signals within the bandwidth will be considered as part of the OOK/ASK -- a wider range can help if you are unsure of the frequency (but it also means other devices have a better chance of causing interference).  For FM you need to make sure the bandwidth is large enough so that the frequencies on the deviation are in range.

## Data rate
The Flipper Zero Sub-GHz communicates with the CC1101 using asynchronous serial mode.  In this mode, a GPIO pin is used to represent the current state of the received signal.  This GPIO pin is updated at 8x the configured data rate.  For example, if your data rate is 4000 then the data will be updated 32,000 times a second or every 31.25 microseconds.  The higher the data rate, the more accurate the Flipper Zero will time the length of the pulses.  Internal CC1101 seems to be find running at a data rate of 115K (which is within 2 microsecond accuracy) however external CC1101 have been reported to only support rates around 15-20K.  When trying to clone a remote with short pulses, you may need to use higher data rates, so your pulses are properly timed.

## ASK/OOK decision boundary
The CC1101 supports 4 dB, 8 dB, 12 dB and 16 dB decision boundary.  This boundary is the strength of the signal relative to the off signal, for the signal to be considered the on signal.

## RSSI
The RSSI value is an estimate of the signal power level.  The rate at which the RSSI value is updated is based on the bandwidth and the filter length.  You can use RSSI to help the Flipper Zero only start recording data when the signal is at least a certain average strength.  This can be helpful if there are other devices far away broadcasting on the same frequency range as the device you are trying to record.

## AGC
The CC1101 supports many settings for automatic gain control (AGC).  The primary registers used are [AGCCTRL2](https://www.ti.com/lit/ds/symlink/cc1101.pdf?#page=85), AGCCTRL1 and AGCCTRL0.  These values impact RSSI, Carrier Sense and other aspects.  

# Region Information - SubGHz
Official firmware has a "Region Information" menu option.  This will display your region (like "US") and the transmit frequency bands that are supported.  See the list of [frequencies](https://docs.flipperzero.one/sub-ghz/frequencies) based on your region.  Your flipper can still do receive in frequencies outside of this list, for example, in the US one of the receive frequencies is 868.35MHz (even though you can't transmit).

If you try to transmit on an unsupported frequency, you will get the "Transmission is blocked" error message.

# Frequency Analyzer - SubGHz
The Frequency Analyzer is helpful to determine what frequency a device is broadcasting on.  If you press the right button on the Flipper Zero you can then use the OK button to toggle how to sort the information.  When looking at this extended view, there is a box showing the max RSSI for the value (if it exceeds a certain limit) each pixel represents 3dB (in groups of 4 pixels or 12dB groups).

| Label | Description |
|-------|-------------|
| Seq D | Order in which frequency was first received (newest to oldest) |
| Seq A | Order in which frequency was first received (oldest to newest) |
| Count D | Ordered by occurrences of the frequency (most to least) |
| Count A | Ordered by occurrences of the frequency (least to most) |
| RSSI D | Ordered by RSSI [signal strength] of strongest signal for frequency (strong to weak) |
| RSSI A | Ordered by RSSI [signal strength] of strongest signal for frequency (weak to strong) |
| Freq D | Ordered by frequency (high to low) |
| Freq A | Ordered by frequency (low to high) |

