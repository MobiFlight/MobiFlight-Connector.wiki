As you continue to build panels you may encounter situations where you have more LEDs to control than there are pins available on your Arduino. The solution is to use a shift register like the [74HC595](https://www.ti.com/lit/ds/symlink/sn74hc595.pdf). These allow you to have individual control of 8 LEDs while only using three pins on the Arduino. With the addition of a fourth pin you can also get PWM control of the LED brightness.

# What you'll need

1. A 74HC595 chip
2. 8 LEDs
3. 8 resistors (220Ω or similar)

# Making the connections

Connect the 74HC595 to your Arduino and LEDs as follows:

For a more detailed tutorial on how to make the connections see [this blog post from Last Minute Engineers](https://lastminuteengineers.com/74hc595-shift-register-arduino-tutorial/).

# Device configuration - shift register

Configure a new device for your Arduino as follows:

Note that you are only mapping the three pins to load data into the 74HC595. The brightness control is configured as a separate device in the next section. If you use different pins than D5, D7, and D9 here is how you should map the dropdowns in MobiFlight to the pins on the 74HC595:

| MobiFlight setting | 74HC595 input | 74HC595 pin |
| --- | --- |
| Latch | RCLK | 12 |
| Clock | SRCLK | 11 |
| Data | SER | 14 |

# Device configuration - brightness

Configure a new device for your Arduino as follows:

Note that the selected pin must support PWM. If you do not want to add support for brightness control skip this step and connect pin 13 of the 74HC595 (~OE) directly to ground.

# MobiFlight configuration - output

For each output you want to assign to an LED configure the output as follows:

The _Select Pins_ dropdown will show eight different possible outputs. Select the output associated with the LED you want to light up based on the output. Add additional output configurations for each additional value you want to display, selecting a different output for the remaining configurations.

# Next steps

The basic shift register support opens up a wide range of possibilities for MobiFlight. While this tutorial walked through using a basic shift register the same concepts apply to other chips that function like shift registers. LED control chips like the TLC5917IN and TLC5940 work the same way with MobiFlight but have the added benefit of ensuring constant current to the LEDs while only requiring a single resistor. While the wiring is slightly different the settings in MobiFlight are the same.