

This Wiki is intended for all people who want to contribute to MobiFlight as a Developer. So if you are one of these people, then **I right away want to say thank you** for your time and effort that you will put into it.

If you are here and you are not a developer and you are just looking for general user documentation then have a look at https://mobiflight.com

## Overview

The MobiFlight project helps to create low-cost flight simulator interfaces for flight simulator enthusiasts and home cockpit builders. It supports different flight simulator platforms already (MS Flight Simulator, Prepar3d and X-Plane) and could be extended to support more. For more general information visit https://mobiflight.com

The MobiFlight project consists of

* [[MobiFlight Connector]] - a .NET Windows application written in C#, and
* [[MobiFlight Firmware]] - a sketch - Arduino code - that is uploaded to supported Arduino boards

All sources are available in the MobiFlight Github-Repository. 

## Let's get started with development

Alright, please take the time and check the following tools and set up your MobiFlight Development Environment

### Setup Development Environment

This is what you need to download and install:

* .NET Framework 4.5+
* Visual Studio Community 2019
* Visual Studio Code
* Arduino IDE
* Git Client

### Clone the MobiFlight Connector Repository

## Getting started with your development environment

### IDE
You need to download the current Arduino IDE at:
[https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)

#### IDE Settings
We have to make sure that your Arduino IDEs finds the libraries that are in the MobiFlight repository.
Therefore we create a sym link (actually a junction) of the "libraries" folder into your sketchbook folder.
Also the Build script for the firmware needs to find your arduino compiler.

Find more information on how to create junctions on Windows 7 or Windows 10 [using the LinkShell Extension](http://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html)

* Create a junction from the External Libraries inside the users sketchbook-folder (see settings) and name it "libraries" - Now all libraries should be found when compiling.
* Create a junction "arduino" from the Arduion IDE folder (e.g. arduino-1.8.0) inside "FirmwareSource" folder

### External Libraries
MobiFlight relies on a couple of publicly avaialble libraries. As long as we don't use submodules or subtree the libraries are fully included in the repository.

**FirmwareSource/libraries**

* AccelStepper - The library for the steppers with acceleration
* Button - A library for software debounced buttons
* CmdMessenger - The main communication library between PC and Arduino (bi-directional)
* EEPROMEx - The library for writing and reading the configuration to and from the EEPROM section
* LedControl - The library for controlling the LED modules
* MF_Modules - Mainly wrapper classes around the original libraries
* RotaryEncoderAcelleration - The rotary encoder library
* TicksPerSecond - To measure time, needed for the energy saving mode

### MobiFlight Libraries

**FirmwareSource/libraries/MFModules**

### MobiFlight Main Sketch

* FirmwareSource/mobiflight_mega - for the MEGA2560
* FirmwareSource/mobiflight_micro - for the Pro Micro
* FirmwareSource/mobiflight_uno - for the Uno

### Building the firmware
Use the build script at /Build/build-firmware.bat and pass in three parameters

1. The solution directory, the base folder where the Mobiflight project resides in, e.g. D:\MobiFlight
2. The version, a string in format X_Y_Z, e.g. 1_7_1 for version 1.7.1 

```
D:\MobiFlight\Build > build-firmware.bat D:\MobiFlight 1_7_1
```

This will build the MobiFlight firmware for all supported platforms.

---
I am currently updating to 1.8.0 - once this is tested, let us all use this version
---

See [[How to develop a new output device]]