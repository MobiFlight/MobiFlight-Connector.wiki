> [!CAUTION]
> This guide is obsolete. See the [updated guide](https://docs.mobiflight.com/midi-devices/) for information on using MIDI devices with MobiFlight.

# Content
MobiFlight currently contains ready to use configurations for the following MIDI boards:
- [Settings](#settings)
- [Supported MIDI boards](#supported-midi-boards)
   - [Behringer X-TOUCH MINI](#behringer-x-touch-mini)
   - [Akai MPD218](#akai-mpd218)
   - [KORG nanoKONTROL2](#korg-nanokontrol2)
   - [Akai MPK MINI PLAY](#akai-mpk-mini-play)
   - [Intech EF44](#intech-ef44)
- [Create your own configuration for a new MIDI board](#create-your-own-configuration-for-new-midi-board)

***
> [!WARNING]  
> For a not yet supported board, you need to create a new configuration file. Without a dedicated configuration file, only some basic buttons do work and user experience is limited. Follow those [instructions](#create-your-own-configuration-for-new-midi-board).
***

# Settings
Settings dialog is opened via `Extras -> Settings -> Peripherals`. 

- General MIDI support can be enabled/disabled. 
- Single MIDI devices can be excluded by removing the checkmark in the active MIDI devices list. 

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/26673978/bd7cd0ed-a160-4d7c-bee6-7b3af5371a5b)

# Supported MIDI boards
The MobiFlight MIDI board configurations are based on the default firmware configurations of the boards. Some MIDI boards require some minor additional changes in their device configuration, usually to be done with a configuration software from the vendor. Follow the descriptions in the respective board chapter.

As an alternative, MobiFlight ships ready to use firmware board configurations, which might be loaded in the board editors. They are installed to the following directory: ```yourInstallationDir\MidiBoards\BoardEditorConfigs```. Use at your own risk.

## Behringer X-TOUCH MINI
Productinfo: [Behringer X-TOUCH MINI](https://www.behringer.com/product.html?modelCode=P0B3M).

Download X-Touch Editor from [Behringer Website](https://www.behringer.com/product.html?modelCode=P0B3M). Software -> Editor for Windows V1.21. Or try this direct [Link](https://mediadl.musictribe.com/download/software/behringer/X-TOUCH/X-TOUCH-EDITORv1-21.zip). Extract and run.

### Necessary default configuration:
- Fader is of type "CC". Exact configuration, see screenshot.
- All Buttons are of type "Note". Exact configuration, see screenshot.
- Encoder Turns are of type "CC". Exact configuration, see screenshot.
- Global channel is expected to be "1". If LEDs do not light up as expected, check this setting.

![fader (Benutzerdefiniert)](https://github.com/MobiFlight/MobiFlight-Connector/assets/26673978/20a09ba5-81c1-486d-9c33-4b557e8cf3dc)
![enoders (Benutzerdefiniert)](https://github.com/MobiFlight/MobiFlight-Connector/assets/26673978/1e53fbae-6c18-4923-85c1-646d566b76c2)
![buttons (Benutzerdefiniert)](https://github.com/MobiFlight/MobiFlight-Connector/assets/26673978/e4d5973c-b09a-4c8f-87e4-aa1171a2e0e8)

### Changes to default configuration:
The Encoders need to be set to “Relative2” Mode. Instructions:

* GLOBAL → Get A
* ENCODERS → Bottom Section → Set all “MIN VALUE” to Relative2
* GLOBAL → Dump A
* GLOBAL → Get B
* ENCODERS → Bottom Section → Set all “MIN VALUE” to Relative2
* GLOBAL → Dump B

![encoderRelative](https://github.com/MobiFlight/MobiFlight-Connector/assets/26673978/bd91cb2c-fa8a-4021-adcb-752e43f63a0e)

## Akai MPD218
Productinfo: [Akai MPD218](https://www.akaipro.com/mpd218).

Download and Install [MPD218 Editor](https://cdn.inmusicbrands.com/akai/attachments/MPD218/MPD218_Editor_v1.0.8.exe)

### Necessary default configuration:
- All Pad Banks are of type Note. Note ranges are 36-51, 52-67 and 68-83.
- All Knobs are of type CC. Ranges are [ 3, 9, 12, 13, 14, 15 ], 16-21 and 22-27.

![defaultMPD218 (Benutzerdefiniert)](https://github.com/MobiFlight/MobiFlight-Connector/assets/26673978/381c7224-a9a5-4f77-ba06-f9c6f28db335)

### Changes to default configuration:
The Knobs need to be set to “INC/DEC 2” Mode. Instructions:

* File → Load From Hardware
* Set all Knobs to TYPE: INC/DEC 2
* File → Send To Hardware

![mpd218knobs](https://user-images.githubusercontent.com/26673978/233827928-8d550bcd-52bf-4d52-9cd7-d77e537b03a8.png)

## KORG nanoKONTROL2
Productinfo: [KORG nanoKONTROL2](https://www.korg.com/us/products/computergear/nanokontrol2/).

Download and install KORK KONTROL Editor. [KORG KONTROL Editor](https://www.korg.com/us/support/download/software/0/159/1354/)

### Necessary default configuration:
- Assigned CC numbers as in the screenshot
- All Knobs and Sliders enabled
- All Buttons need to be of Type "Control Change", Button Behavior "Momentary" and Off Value "0".

![korgDefaultConfig](https://github.com/MobiFlight/MobiFlight-Connector/assets/26673978/9acf3093-9eb5-4b72-a276-605ebad84b02)

### Changes to default configuration:
LED Mode should be set to “External”. Instructions:

* Communication → Receive Scene Data
* CONTROL → Common→ LED Mode: External
* Communication → Write Scene Data

![korgled](https://user-images.githubusercontent.com/26673978/233828009-6f49ef73-3066-47cd-b29b-043d85166f2b.png)

## Akai MPK MINI PLAY
Productinfo: [Akai MPK MINI PLAY](https://www.akaipro.com/mpk-mini-play-mpkminiplay).

### Necessary default configuration:
Just take care that you are in the standard octave.

![defaultConfigMini (Benutzerdefiniert)](https://github.com/MobiFlight/MobiFlight-Connector/assets/26673978/43eda7c9-3a57-4d14-ac4e-1ca262b28a2c)

## Intech EF44
Productinfo: [Intech EF44](https://intech.studio/shop/modules/ef44).

Download and install [Grid Editor](https://intech.studio/products/grid-editor).

Save [[EF44 Profile]] to a json file like "Mobiflight-SessionProfile.json" and load in editor.

***

# Create your own configuration for new MIDI board

Main MIDI messages are CC (Control Change) and NoteOn/NoteOff. Each message consists of a channel number, id and a value. Without a configuration file all Note and CC messages are mapped to Button press. To examine the default mapping, activate logging in MobiFlight via `File->Settings->Logging:Enabled.` Each message shows in a pattern like CHANNEL_ID. For example CC 1_50 is a Control Change message with id 50 and channel number 1.

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/26673978/1cf2491c-313d-4c17-b70e-aa0f83db4157)

For more detailed examinations use MidiMonitor and MidiMessageSender in [SimpleMidiLib](https://github.com/Koseng/SimpleMidiLib/releases).

To fully support a new MIDI board, create a new configuration file in the MidiBoards subdirectory in the MobiFlight installation folder, similar to `mpd218.midiboard.json`. The "InstanceName" attribute must match the identification string of the MIDI board. Documentation of the parameters is in `mfmidiboard.schema.json`. A nice editor with json schema support is Visual Studio Code. 

For support, or if you created a new configuration which shall be included, contact the developers in the MobiFlight [Discord](https://discord.gg/U28QeEJpBV). 

