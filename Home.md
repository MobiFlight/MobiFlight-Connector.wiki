This open source project integrates standard hardware with your flight simulator - MobiFlight allows you to build your individual cockpit in a fast, cheap and super-flexible way!

## How to get started
If you are new to MobiFlight, the best way to get started is to visit the official [MobiFlight Website](https://mobiflight.com). There you can find the [official documentation](https://www.mobiflight.com/en/documentation/software.html) (which unfortunately is a bit outdated), specific [tutorials](https://www.mobiflight.com/en/tutorials.html), and [Community Guides](https://www.mobiflight.com/en/tutorials/community-guides.html).

Also check out the [MobiFlight Youtube Channel](https://www.youtube.com/channel/UCxsoCWDKRyu3MpQKNZEXUYA) and [Community Videos](https://www.mobiflight.com/en/tutorials/community-guides/youtube-video-tutorials.html).

[Mobiflight introductory video 2023](https://youtu.be/pS8KGfYRNrY)

The Github Wiki is a new place where we are starting to collect more up-to-date information as a community effort. So visit this page frequently for new updates.

### Installation
* [MobiFlight Connector installation](MobiFlight-Connector-Installation) &nbsp; <a href="https://www.youtube.com/watch?v=QClMNh4FV58"><img width="50px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/90/Logo_of_YouTube_%282013-2015%29.svg/2560px-Logo_of_YouTube_%282013-2015%29.svg.png" /></a>
* [Mobiflight Connector BETA version installation](Mobiflight-Connector-BETA-version-installation)
* [Overview of supported boards](Modules)
* [Flash module with MobiFlight firmware](Flash-module-with-MobiFlight-firmware)
* [[Verifying the WASM module installation and locating the MSFS2020 community folder]]
* [[Verifying the WASM module installation and locating the MSFS2024 community folder]]
* [[Using a Winwing FCU with MobiFlight]]
* [[Using VKB controllers with MobiFlight]]

### MobiFlight Connector - User Interface
* [Mobiflight Connector Main Window](Mobiflight-Connector-Main-Window)
* [Input and Output devices](Input-and-Output-devices)
* [Input Actions](Input-Actions)
* [Joystick Support](Joysticks)
* [Midi Boards Support](Midi-Boards)
* [Sim Variables (for Output)](Sim-Variables-(for-Output))
* [Merging configuration files](Merging-configuration-files)
* [Disabling specific COM ports](disabling-specific-com-ports)
* [MobiFlight Connector Files Structure](MobiFlight-Connector-Files-Structure)
* [MobiFlight Connector How does it work](MobiFlight-Connector-How-does-it-work)
* [Modules Reset to factory default](Modules-Reset-to-factory-default)

### Tips & tricks
* [Providing-logs-from-MobiFlight](https://github.com/MobiFlight/MobiFlight-Connector/wiki/Providing-logs-from-MobiFlight)
* [Supported Module is not recognized correctly](Module-Not-Recognized)
* [Command Line Parameters to control MobiFlight start](Command-Line-Parameters)
* [Connecting Mobiflight to MSFS2020 from a remote PC](Connecting-Mobiflight-to-MSFS2020-from-a-remote-PC)

## Examples and tutorials
### Basic stuff
* [Getting Started 2023 Youtube video (Sebastian)](https://www.youtube.com/watch?v=pS8KGfYRNrY&t=94s&ab_channel=MobiFlight)&nbsp; <a href="https://www.youtube.com/watch?v=DuJetX3nACA"><img width="50px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/90/Logo_of_YouTube_%282013-2015%29.svg/2560px-Logo_of_YouTube_%282013-2015%29.svg.png" /></a>
* [Examples Output LEDs](Examples-Output-LEDs)
* [Examples Input Switch](Examples-Input-Switch)
* [[Using three-position switches]]
* [Example Analog Input Potentiometer](Example-Analog-Input-Potentiometer)
* [Example Landing Gear Lights with SimConnect Events](Example-Landing-Gear-Lights-with-SimConnect-Events)
* [Example Encoder with SimConnect Events](Example-Encoder-with-SimConnect-Events)
* [Using an LCD display with Mobiflight (Helimech)](https://www.youtube.com/watch?v=DuJetX3nACA&ab_channel=HeliMech)&nbsp; <a href="https://www.youtube.com/watch?v=DuJetX3nACA"><img width="50px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/90/Logo_of_YouTube_%282013-2015%29.svg/2560px-Logo_of_YouTube_%282013-2015%29.svg.png" /></a>
* [Cockpit lights logic for warning lights, power and lights test function](Cockpit-lights-logic-for-warning-lights,-power-and-lights-test-function)

### 7-Segment Displays
* [Example 7 segment display](Example-7-segment-display)
* [Tutorial Setting up 7-segment LED modules with SimConnect Events](Tutorial-Setting-up-7-segment-LED-modules-with-SimConnect-Events)
* [PropWashSim 7-segment displays](https://github.com/MobiFlight/MobiFlight-Connector/wiki/PropWashSim-7%E2%80%90segment-displays)

### Stepper and Servo motors
* [Tutorial Easy Driver and x.27 or x.40 Stepper Motor](Tutorial-Easy-Driver-and-x.27-or-x.40-Stepper-Motor)
* [How to Directly Drive x.27 or x.40 Stepper Motors](How-to-Directly-Drive-x.27-or-x.40-Stepper-Motors)
* [Using the TB6600 stepper motor driver in MobiFlight](Using-the-TB6600-stepper-motor-driver-in-MobiFlight)
* [Using Stepper Motor with Mobiflight (Captain Bob)](https://www.youtube.com/watch?v=62EG17zYyzs&t=80s&ab_channel=CaptainBob-FlightSimulation)&nbsp; <a href="https://www.youtube.com/watch?v=62EG17zYyzs"><img width="50px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/90/Logo_of_YouTube_%282013-2015%29.svg/2560px-Logo_of_YouTube_%282013-2015%29.svg.png" /></a>
* [Example Servo motor](Example-Servo-motor)
* [Configuring PMDG 737 Parking Brake Lever Auto-Release with a Servo in Mobiflight](Configuring-PMDG-737-Parking-Brake-Lever-Auto-Release-with-a-Servo-in-Mobiflight)
* [Wiring and configuring a Stepper Motor for PMDG 737 Auto-Throttle](Wiring-and-configuring-a-Stepper-Motor-for-PMDG-737-Auto-Throttle)
* [Using a servo motor for an elevator trim indicator](Using-a-servo-motor-for-an-elevator-trim-indicator)

### Multiplexers and Shift Registers
* [Beginner's guide to input multiplexers](Beginner's-guide-to-input-multiplexers)
* [Key Matrix with standard MobiFlight and Multiplexers](Key-Matrix-with-standard-MobiFlight-and-Multiplexers)
* [Adding lots of buttons with an input shift register](Adding-lots-of-buttons-with-an-input-shift-register)
* [Controlling LEDs with an output shift register](Controlling-LEDs-with-an-output-shift-register)
### Flight Sim Panel Construction
* [[Workflow for Creating Flight Simulation Panels ‐ Part 1]]

### Other topics
* [Playing-sounds-by-sending-keystrokes-to-AutoHotKey](Playing-sounds-by-sending-keystrokes-to-AutoHotKey)
* [Raspberry Pi Pico (RP2040) Level Shifting (3.3V->5V) to interface with other ICs](https://github.com/MobiFlight/MobiFlight-Connector/wiki/Raspberry-Pi-Pico-(RP2040)-Level-Shifting-(3.3V-%E2%80%90--5V)-to-interface-with-other-ICs)
* [[Using the selector knob on a Honeycomb Bravo]]
* [[Controlling the brightness of LEDs and 7-segment modules]]
* [[Using an adjustable 12 position switch as a GA starter]]
* [[Brightness of LCD displays with I2C]]
* [[Transponder with one rotary]]
* [Tutorial for Airbus VS display via 7-Segment LED Module](Tutorial-for-Airbus-VS-display-via-7-Segment-LED-Module)
* [Baron G58 Tutorial Gear, Flaps, Mags, ELT Input Output Programming](https://github.com/MobiFlight/MobiFlight-Connector/wiki/Baron-G58-Wiki.-Includes-custom-programming-and-wiring-for-Gear,-Flaps,-Mags-&-ELT)
* [Baron G58 Using a Real Magneto Switch](Baron-G58-Using-a-Real-Magneto-Switch)
* [Using Third Party Arduino Based Hardware with MobiFlight](https://github.com/MobiFlight/MobiFlight-Connector/wiki/Using-third-party-Arduino-based-hardware-with-MobiFlight)

### MSFS2020
* [How To Assign Honeycomb Bravo Buttons To The FBW A320 (by JPGame)](https://jp-game.com/honeycomb-bravo-throttle-and-fbw-a320-button-assignments/)
* [[MSFS2020 Configuring an External Chronometer in Mobiflight]]
* [Adding workarounds to access B: events in MSFS2020 for Mobiflight](http://www.badcasserole.com/adding-workarounds-to-msfs2020-for-mobiflight/)
* [[MSFS2020 Transponder Keypad and Display on 7-Segment Module]]
* [[MSFS2020 Short, Long and Double Press Button Configuration]]
* [[MSFS2020 RPN Tips and Tricks]]
* [[MSFS2020 Using the Custom Input Code Box]]
* [[MSFS2020 Install WASM module and Event List]]
* [[MSFS2020 How to Create and Use User Defined Lvars]]
* [[MSFS2020 How to Create a Blinking LED configuration]]
* [[MSFS2020 User Defined WASM Module Events Best Practices]]
* [[MSFS2020 Developer Mode, Model Behavior dialog and Console window]]
* [MSFS2020 Hubhop online events and variables database](https://hubhop.mobiflight.com/#/)
* [MSFS2020 Hubhop Tools - Potentiometer RPN code generator](https://hubhop.mobiflight.com/tools/)
* [[MSFS2020 PMDG 737‐700 List of Events that require use of FSUIPC7]]
* [MSFS2020 PMDG 737‐700 Calibrate throttle idle and reverse thrust using interpolation (Valkyrie)](https://youtu.be/3vnOvA1uQZY?si=cejlK2NfqkQafSIK)<img width="50px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/90/Logo_of_YouTube_%282013-2015%29.svg/2560px-Logo_of_YouTube_%282013-2015%29.svg.png" />
* [[MSFS2020 PMDG 737-700 Chrono unit functions implemented in Mobiflight]]
* [[Using encoder to drive a value back and forth within a given range]]

### X-Plane
* [[Getting started with XPlane]]
* [[Workaround-for-hold‐events-like-engine-starter-key-using-VJoy]]

### Mobiflight Liveries
* [MSFS2020 Get your free Mobiflight themed CJ4 livery here](https://github.com/MobiFlight/MobiFlight-Connector/files/8633515/cj4-livery-mobiflight.zip)

### Technical info
* [USB power delivery considerations](USB-power-supply-considerations)
* [[Generics about Multiplexers in MobiFlight]]
* [[A very quick guide to ordering PCBs online on JLCPCB]]

### Workshops
* [MobiFlight Workshop - Beginner](workshop-beginner)
* [MobiFlight Workshop - Advanced](workshop-advanced)

### Community Boards & Devices
* [[Adding a custom board to MobiFlight]]
* [User guide - Community Board and Custom Devices](User-guide-‐-Community-Board-and-Custom-Devices)
* [Developing your own custom devices/boards](https://github.com/MobiFlight/CommunityTemplate)

### Additional information
* [[FAQ]]
* If you are a developer check out our [[Developer Guide]]
* [[MSFS2020 SimConnect]]
* [[How board detection and firmware flashing works]]
* [[Licenses]]
* [[Winwing current MobiFlight profiles overview]]