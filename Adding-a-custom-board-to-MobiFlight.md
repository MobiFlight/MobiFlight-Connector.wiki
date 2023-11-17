If you want to setup an own custom device and the above mentioned files nedd not to be modified (hopefully for the most cases), follow the steps under [Setup Custom Device](https://github.com/MobiFlight/MobiFlight-Connector/wiki/How-to-setup-a-custom-device).

If you want to use an existing custom device which is now supported like:
* FCU/EFIS display from KAV simulation
* sending data via I2C (Generic I2C device)
* GNC255 display as base for your own extensions

[jump below](https://github.com/MobiFlight/MobiFlight-Connector/wiki/Adding-a-custom-board-to-MobiFlight#how-to-use-custom-devices-supported-from-mf)

If your custom device needs modifications in one or more existing devices or other base files, follow the next steps.

## Adding a custom board
MobiFlight supports adding custom boards (typically a custom PCB with an on-board microcontroller) without having to modify the desktop connector software. By building a custom version of the firmware and adding a `.board.json` file for your board you can have MobiFlight detect your board, have different maximum device counts, and control when firmware updates get applied to your board.

This wiki outlines the steps required to do this, using a custom radio PCB built around an RP2040 chip as the example.

## Step 1: Modifying the firmware

In order for MobiFlight to recognize the custom PCB as a specific type of board you need to compile the firmware with a custom value for the `MOBIFLIGHT_TYPE`. This value is located in the `MFBoards.h` file that corresponds to the microcontroller type and can get be overwritten by adding:

```C++
'-DMOBIFLIGHT_TYPE="Custom Radio"'
```

into section `build_flags =` within the platformio.ini file.

Optionally you can modify the `MOBIFLIGHT_NAME`, which specifies the default name for the board when it is initially detected by MobiFlight. It is done in the same way as `MOBIFLIGHT_TYPE` by adding `MOBIFLIGHT_NAME` in the same section of the `platformio.ini` file:

```C++
'-DMOBIFLIGHT_NAME="Custom Radio"'
```

If both are added, it should look like:
```C++
build_flags = 
	${env.build_flags}
	'-DMOBIFLIGHT_TYPE="Custom Radio"'
        '-DMOBIFLIGHT_NAME="Custom Radio"'
	-I./_Boards/Atmel/Board_Mega
```

In addition the #define values for the various input/output types can be modified, e.g. to increase the number of available buttons or LCD displays.

## Step 2: Setting the firmware version

If you are manually building the firmware locally for distribution you should force the version number of the firmware to something other than the default by modifying the `get_version.py` file to [specify an explicit version number](https://github.com/MobiFlight/MobiFlight-FirmwareSource/blob/e9b757cf41e9448b59e68dc85793a7ad08de67df/get_version.py#L11). The version number should be [at least 2.4.2](https://github.com/MobiFlight/MobiFlight-Connector/blob/e816d3ab65bbb2422163c8a4436e2aa78c81ba50/MobiFlight/MobiFlightModule.cs#L29C1-L36C1)
so MobiFlight knows the firmware supports regenerating serial numbers, setting the board name, TM1637 displays, and custom devices.

## Step 3: Creating a `.board.json` file for the desktop app

MobiFlight uses `.board.json` files located in the `Boards` folder to know what types of boards are supported and how to detect them. Custom PCBs should create a new `.board.json` file with the settings necessary for the custom board.

Since the board in this example is based on an RP2040 chip, create a copy of the `raspberrypi_pico.board.json` file and call it `custom_radio.board.json`. Then edit the file and change the `MobiFlightType` entry to match the value specified in the firmware:

```JavaScript
    "MobiFlightType": "Custom Radio",
```

You can also modify the `ModuleLimits` values to match whatever increased device limits were compiled into the firmware.

Don't forget to change the `LatestFirmwareVersion` to match the version number set in step 1.

## Step 4: Testing it all out

To test this all works put a copy of your custom `board.json` file in the `Boards` folder of the connector on the desktop. Put the firmware in the `firmware` folder. Connect your custom PCB then run MobiFlight.

If there is no custom firmware on the custom board yet MobiFlight should report an ambiguous device connected. Then, in the modules dialog, you should be able to right click on the board and select `Update firmware` which will display `Custom Radio` as one of the options.

If the board already has the firmware installed on it MobiFlight should detect it and automatically show it as a `Custom Radio` board in the modules dialog.

## Additional details

Boards without MobiFlight firmware installed are detected based on the VID/PID of the board. The list of valid VID/PIDs used to identify your board are defined in the `.board.json` file and can be modified by editing the `HardwareIDs` property in the file. Since all boards that use the same microcontroller will have the same VID/PID this means your custom PCB will be detected as an ambiguous device the first time it is used with MobiFlight.

To avoid this and give your users the best initial experience it is best practice to ship your boards with your custom firmware pre-installed. Boards that have MobiFlight firmware already installed are detected using the `MobiFlight Type` value instead of the VID/PID. With the custom firmware pre-installed and the correct `.board.json` file added to the `Boards` folder, MobiFlight will automatically know your board is custom and will use the custom values from the board file when connected.

## How to use Custom Devices supported from MF

Mobiflight supports some Custom Deiveces per default.
For now these Custom Deiveces are:
* FCU and EFIS display from KAV Simulation
* Generic I2C
* a simple GNC255 display as a base to extend according your needs

To use one of these devices you have to do some further steps.
Within the `/Boards` folder of your Mobiflight installation folder there are two board.json files (KAV displays and generic I2C support) marked as inactive. Delete the `.inactive`to get them recognized by the connector. If you want to use the basic GNC255 display you have to download the board.json file from the Custom Device reposority https://github.com/MobiFlight/MobiFlight-CustomDevices within the folder `Mobiflight/GNC255/_connector_files`. You have also to copy the device.json file to the folder `/Devices` within your Mobiflight installation folder.

If you want to use these Custom Devices on a Raspberry Pi Pico, you have to copy the xyz_pico.board.json file to your `/Boards` folder.

The last step is to get the required firmware file. For now only the firmware for KAV's FCU and EFIS display for the mega is under the folder `/firmware` available. For the generic I2C device and basic GNC255 display the firmware files can be found under https://github.com/MobiFlight/MobiFlight-FirmwareSource/releases. Once you opened this link click on `Assets` and all available firmware files are listed.

There is one special Custom Device named `all_CustomDevices`. This version has all 3 Custom Devices included. Copy all missing device.json files, all missing board.json files (after renaming the existing) and the firmware file to the respective folder like decribed above.

As a last step start Mobiflight, open Mobiflight Modules and click an `Update firmware`. You can choose which firmware version could be flashed. Choose the one for the Custom Device you want to use. If you have already installed a standard firmware on your board, you have to reset the board before uploading the custom firmware. Be sure that you have saved your config to your local drive! 

Once you have this done, you can click on _Add Device_->_Custom Device_ and all custom devices will be listed which are supported from this FW version you have uploaded before. If you have already installed a firmware on the board you want to use for Custom Devices, you have to reset the board before flashing the new firmware. But caution, an already existing config will also be deleted!