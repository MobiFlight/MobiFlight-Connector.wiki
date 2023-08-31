# Introduction
This page describes techniques to shift the logiv levels of a microcontroller running at 3.3 V supply to interface with other ICs running at 5.0 V supply.

The main focus is Raspberry Pi Pico boards or custom boards using the RP2040 microcontroller.
But the same techniques can be applied to other microcontrollers and boards running at 3.3 V as well.

# Tutorial
## RP2040 output voltages
Mikrocontrollers like the Raspberry Pi RP2040 cannot be powered with a 5 V supply voltage. They require a regulated supply voltage of 3.3 V (they can actually be operated with as little as 1.8 V, but 3.3 V are typical for many applications). Due to this supply voltage, the I/O pins also operate at 3.3 V levels.
The [RP2040 datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf) provides the electrical specifications of the output voltages if a pin (configured as an output) is driven HIGH:
![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/143515984/6602a625-54df-4e9e-ac4b-89d1cca32a9b)
![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/143515984/962776a9-08c2-45ab-9707-97e9b3d3d1db)
It can be seen that even at 3.3 V supply, the output voltage at a HIGH logic level can be as low as 2.62 V.

This is too low for many external ICs to be safely detected as HIGH logic level.

### Standard Logic Families
[Texas Instruments](https://discord.com/channels/608690978081210392/1145769173176287312/1145777143326969946) provides a guideline about the different "logic levels" (e.g. CMOS, TTL) or "logic families" (HC, HCT).
![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/143515984/bc892f29-d639-4a50-8da8-68e020887be5)
As the image shows, 5V TTL ICs (e.g. 74HCTxxx) will accept the output voltage of the RP2040, since they require only 2.0 V as "input high voltage" VIH. 5V CMOS ICs (e.g. 74HCxxx) will not (safely) accept the output voltage of the RP2040, since they require 3.5 V as "input high voltage" VIH. These values are "worst case" values. This means, in reality it can work, but not reliable.


## Example: MAX7219

