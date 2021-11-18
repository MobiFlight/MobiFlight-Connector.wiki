### Setting up 7-Segment LED modules with Mobiflight and SimConnect Events

**WORK IN PROGRESS - COME BACK LATER**

The type of 7-segment LED modules supported in Mobiflight is the MAX7219 chip.  MAX7219 is an integrated serial input/output common-cathode display driver that is very popular for arduino projects.  A commonly found package in all the online stores is the one using this chip with eight numeric display blocks.  These complete modules are used often to display numeric information in simulator panels such as speed, or heading settings in an autopilot or the barometric pressure setting for the altimeter.

Here is a picture of these modules and a typical schematic diagram of how they are connected.

![MAX7219 LED MODULE2](https://user-images.githubusercontent.com/86563553/142298779-75301a6a-f4d5-4061-b59b-8b59ffedb041.jpg)

In addition to the power and ground wires, only three additional connections are needed to the Mobiflight module board digital pins. If needed, several modules data lines can be connected in daisy chain.  Because these modules contain a diode to protect the components from erroneously applying the power, the voltage drop introduced by these diodes makes daisy chaining the power connections beyond two or three boards difficult.  Individual 5v wiring to each module is the solution.  The data lines do not have this limitation.




