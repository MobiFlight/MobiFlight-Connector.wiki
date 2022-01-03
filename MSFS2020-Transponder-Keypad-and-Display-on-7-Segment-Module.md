### How to Mimic the FBW A320 ATC Keypad and Display

**WORK IN PROGRESS - PLEASE COME BACK LATER**

In this tutorial we will configure Mobiflight to mimic the operation of the ATC (Transponder) panel keypad of the FlyByWire A320 mod airplane.  Our focus will be only on mimicking the behavior of the keypad and display, using RPN in both input and output configurations.

### The A320 ATC Panel

The keypad has 9 keys, 8 numeric (numbers 0 to 7) plus a CLR key.  The display shows the four octal digits transponder code.  In normal operation, the numeric keys are disabled and the CLR key is pressed once or twice, depending on the action needed.  Press CLR once to delete and reenter the last number, or press twice to delete the four digits and reenter the entire code.  The led display will show the transponder code in normal operation or each new digit from left to right, when entering a new transponder code.  The CLR key can be pressed at any time during entering a new code to delete the last number entered, or press twice to restart the code entry. This is the behavior we intend to reproduce in our external ATC panel keypad and display.

![A320 ATC panel](https://user-images.githubusercontent.com/86563553/147895553-b9ab3ab0-b258-4aa1-919e-576ebf875770.jpg)

### Preparations

We will need to have a 

* Any supported Arduino board (Mega, Pro Micro, Uno, Nano)
* One MAX7219 eight digit 7-Segment LED display module,  and 
* Nine buttons for the keypad
* Working installation of MSFS2020 and Mobiflight

We assume that you know how to wire the 7-segment display module and buttons to your Arduino board.  If not, please pause this tutorial and refer to more basic tutorials already available on how to wire and configure devices with Arduino and Mobiflight.

