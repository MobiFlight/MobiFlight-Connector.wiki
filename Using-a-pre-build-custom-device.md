## Community Boards & Custom Devices

> [!NOTE]
> This article is for users who would like to install a Community Board firmware with Custom Device support.

If you are a developer, and if you are looking for a tutorial on how to create a Community Board with custom devices, then check out our [GitHub Template Repository](https://github.com/MobiFlight/CommunityTemplate).


## Installation
The installation of a Community Board is as simple as unzipping a file and copying the content to the right folder.

**Prerequisite**: You will need a zip-file that contains all the files that are required to install a Community board with custom devices successfully. You can download it from the website of the project that offers the Community Board.

> [!NOTE]
> For this guide, we will be using the standard MobiFlight Community Devices for illustration. They already come pre-installed with MobiFlight, but we can take the official zip-file for showing the steps.
>
For installing the required Community Boards perform the following steps:

1. Download the Community Board zip-file, e.g. LINK-STILL-MISSING
1. Open you Windows Explorer, using <kbd>Win</kbd>+<kbd>E</kbd>
1. In the file path window, paste `%LocalAppData%\MobiFlight\MobiFlight Connector\Community`
1. Unzip the zip-file content to the Community folder
1. Restart MobiFlight Connector

## Upload community board firmware
Now that you installed the necessary files for the Community Board and custom device, it is time to try it. You will need a board that is compatible with MobiFlight and with the Community Board. Normally, Arduino Mega 2560 should always be supported. Please check with the information from the Community Board provider for compatibility with other boards.

> [!TIP]
> Try the MobiFlight GNC255 for following along with this guide.
> MobiFlight GNC255 Community Board is included in MobiFlight Connector version 10.0 or newer

To upload the Community Board firmware to your board, perform the following steps:
1. Start MobiFlight
1. Connect a compatible MobiFlight board
1. Ignore any firwmare update notification by MobiFlight
1. Go to the Board Settings
1. Select the Board that you want to use with the Community Board firmware
1. **Optional step:** 
   In case the board currently has official MobiFlight firmware installed, "Reset Board" first.
1. Right-click on the board again, now you will have additional options available
   * If you want to use a partner board firmware, take a look at the first level
   * If you want to use a community board firmware, take a look at the entries in "Community"
1. Select the Community Board of your choice, confirm the firmware upload dialog

Congratulations, your board now successfully has the Community Board firmware installed. You will now also be able to add the respective custom devices that are supported by the Community Board.

## Adding custom devices
Now, that you have your board flashed with Community Board firmware, you will have additional Custom devices as options in the Device menu.

> [!NOTE] 
> Adding, configuring, removing custom devices is working pretty much the same like standard MobiFlight devices

Perform the following steps:
1. Right-click on the Community board
1. Select "Add devices" and navigate to the "Custom devices" sub-menu
1. Select the device of your choice, e.g. GNC255 LCD
1. Click on the newly added device to review the device settings
   * Verify selected pins or i2c address for proper connection
   * Optionally, adjust the name to your liking

## Using custom devices
Ok, so you managed to upload the firmware, and to add one or more custom devices to your board. Now it's the time to try it.

For trying out the custom device, perform the following steps:
1. Close the Settings Menu
1. Create a new `Output config`, e.g. My Custom Device
1. Click on the Edit-Button (...) to open the `Output Config Wizard`
1. In the `Output Config Wizard`, click on `Display` tab
1. Select your Community Board from the list
1. Select your Custom device from the list
1. Check the different message types and values that are available
1. Click on Start and Stop on the Test Panel
1. Experiment with different test values to get familiar with the possibilities of the custom device and its different message types

> ![NOTE]
> Message types and possible values depend on the individual custom device. 
> Check out the specific documentation of the respective Community Board and Custom device to learn how you can use it.

Congrats! You configured and tested your Community Board with its custom devices.

