> DISCLAIMER: Midi support not yet released

## Content

- [Supported midi boards](#supported-midi-boards)
- [Create configuration for new midi board](#create-configuration-for-new-midi-board)

***

## Supported midi boards
MobiFlight currently contains ready to use configurations for the following midi boards:

* [Behringer X-TOUCH MINI](https://www.behringer.com/product.html?modelCode=P0B3M)
* [Akai MPD218](https://www.akaipro.com/mpd218)
* [KORG nanoKONTROL2](https://www.korg.com/us/products/computergear/nanokontrol2/)
* [Akai MPK MINI PLAY](https://www.akaipro.com/mpk-mini-play-mpkminiplay)
* [Intech EF44](https://intech.studio/shop/modules/ef44)

Some midi boards require some minor changes in their device configuration which usually can be done with a configuration software from the vendor.

### Behringer X-TOUCH MINI
Download X-Touch Editor from [Behringer Website](https://www.behringer.com/product.html?modelCode=P0B3M). Software -> Editor for Windows V1.21. Or try this direct [Link](https://mediadl.musictribe.com/download/software/behringer/X-TOUCH/X-TOUCH-EDITORv1-21.zip). Extract and run.

The Encoders need to be set to “Relative2” Mode. Instructions:

* GLOBAL → Get A
* ENCODERS → Bottom Section → Set all “MIN VALUE” to Relative2
* GLOBAL → Dump A
* GLOBAL → Get B
* ENCODERS → Bottom Section → Set all “MIN VALUE” to Relative2
* GLOBAL → Dump B

![xtoucheditor](https://user-images.githubusercontent.com/26673978/233827818-8d47b9ad-5d73-4c0b-a0e4-0d8ebc388198.png)

### Akai MPD218
Download and Install [MPD218 Editor](https://cdn.inmusicbrands.com/akai/attachments/MPD218/MPD218_Editor_v1.0.8.exe)

The Knobs need to be set to “INC/DEC 2” Mode. Instructions:

* File → Load From Hardware
* Set all Knobs to TYPE: INC/DEC 2
* File → Send To Hardware

![mpd218knobs](https://user-images.githubusercontent.com/26673978/233827928-8d550bcd-52bf-4d52-9cd7-d77e537b03a8.png)

### KORG nanoKONTROL2
Download and install KORK KONTROL Editor. [KORG KONTROL Editor](https://www.korg.com/us/support/download/software/0/159/1354/)

LED Mode should be set to “External”. Instructions:

* Communication → Receive Scene Data
* CONTROL → Common→ LED Mode: External
* Communication → Write Scene Data

![korgled](https://user-images.githubusercontent.com/26673978/233828009-6f49ef73-3066-47cd-b29b-043d85166f2b.png)

### Akai MPK MINI PLAY
Just take care that you are in the standard octave.

### Intech EF44
Download and install [Grid Editor](https://intech.studio/products/grid-editor).

Save [[EF44 Profile]] to a json file like "Mobiflight-SessionProfile.json" and load in editor.

***

## Create configuration for new midi board

Main midi messages are CC (Control Change) and NoteOn/NoteOff. Each message consists of a channel number, id and a value. Without a configuration file all Note and CC messages are mapped to Button press. To examine the default mapping, activate logging in MobiFlight via `File->Settings->Logging:Enabled.` Each message shows in a pattern like CHANNEL_ID. For example CC 1_50 is a Control Change message with id 50 and channel number 1.

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/26673978/1cf2491c-313d-4c17-b70e-aa0f83db4157)

For more detailed examinations use MidiMonitor and MidiMessageSender in [SimpleMidiLib](https://github.com/Koseng/SimpleMidiLib/releases).

To fully support a new midi board, create a new configuration file in the MidiBoards subdirectory in the MobiFlight installation folder, similar to `mpd218.midiboard.json`. The "InstanceName" attribute must match the identification string of the midi board. 

For support, or if you created a new configuration which shall be included, contact the developers in the MobiFlight Discord. 

