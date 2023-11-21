## How to use a pre-build Custom Device

Mobiflight supports some Custom Deiveces per default.
For now these Custom Deiveces are:
* FCU and EFIS display from KAV Simulation
* Generic I2C
* a simple GNC255 display as a base to extend according your needs

To use one of these devices you have to do some further steps.
Within the `/Boards` folder of your Mobiflight installation folder there are two board.json files (KAV displays and generic I2C support) marked as inactive. Delete the `.inactive`to get them recognized by the connector. If you want to use the basic GNC255 display you have to download the board.json file from the [Custom Device reposority](https://github.com/MobiFlight/MobiFlight-CustomDevices) within the folder `Mobiflight/GNC255/_connector_files`. You have also to copy the device.json file to the folder `/Devices` within your Mobiflight installation folder.

If you want to use these Custom Devices on a Raspberry Pi Pico, you have to copy the xyz_pico.board.json file to your `/Boards` folder.

The last step is to get the required firmware file. For now only the firmware for KAV's FCU and EFIS display for the mega is under the folder `/firmware` available. For the generic I2C device and basic GNC255 display the firmware files can be found under [Firmaware Releases](https://github.com/MobiFlight/MobiFlight-FirmwareSource/releases). Once you opened this link click on `Assets` and all available firmware files are listed.

There is one special Custom Device named `all_CustomDevices`. This version has all 3 Custom Devices included. Copy all missing device.json files, all missing board.json files (after renaming the existing) and the firmware file to the respective folder like decribed above.

As a last step start Mobiflight, open Mobiflight Modules and click an `Update firmware`. You can choose which firmware version could be flashed. Choose the one for the Custom Device you want to use. If you have already installed a standard firmware on your board, you have to reset the board before uploading the custom firmware. Be sure that you have saved your config to your local drive! 

Once you have this done, you can click on _Add Device_->_Custom Device_ and all custom devices will be listed which are supported from this FW version you have uploaded before. If you have already installed a firmware on the board you want to use for Custom Devices, you have to reset the board before flashing the new firmware. But caution, an already existing config will also be deleted!