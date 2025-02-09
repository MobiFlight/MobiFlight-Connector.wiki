> [!CAUTION]
> This tutorial is obsolete. See the [updated documentation](https://docs.mobiflight.com/devices/stepper-motor/) to learn how to use stepper motors with MobiFlight.

For this tutorial, you need the following components
* MobiFlight Connector
* MobiFlight Compatible Arduino with the newest MobiFlight Firmware
* x27 Stepper (Singleshaft) and/or x40 (DoubleShaft) Stepper
* Soldering Iron, Soldering tin, wires

Connect the wires to consecutive pins in your Arduino:

[![x27-stepper-wiring.jpg](https://i.postimg.cc/HxVTCKhM/x27-stepper-wiring.jpg)](https://postimg.cc/dkPb2WvQ)

Go to "MobiFlight Modules"

Add a new device (Stepper Motor), then configure the pins, so that Pin 2 and Pin 3 are swapped:

![Pinout](https://cdn.discordapp.com/attachments/804427301248303115/979509105901309962/unknown.png)

It is important to have these two pins swapped otherwise the stepper will just buzz around angrily.

Under "Output" create a row, and name it what you'd like. Don't forget to check the active box.
[![Airspeed.png](https://i.postimg.cc/rphtJB4R/Airspeed.png)](https://postimg.cc/xkzCjFt9)

Configure the stepper to whatever you'd like.

[![Configure-it-to-whatever-you-d-like.png](https://i.postimg.cc/MTNfk1dW/Configure-it-to-whatever-you-d-like.png)](https://postimg.cc/ft7RmtGF)

Under display, choose your stepper and insert your sim/stepper value.
For me I found moving the stepper 729 steps gives 360 degrees of motion.
The stepper has 315 degrees maximum so I set this as the test value.

[![Arduino-config.png](https://i.postimg.cc/RVc686fB/Arduino-config.png)](https://postimg.cc/gn22L0NS)


This was written by [Captain Bob](https://captainbobsim.com/blog/) with help from Discord Members @Ralf (elral66), @Tuomas Kuosmanen (tigertfly), @Jaime Leon and @John Toroid Thank you so much for helping me get it to work!