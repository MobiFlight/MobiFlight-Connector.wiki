MobiFlight supports a wide range of connected boards, both official (like Arudinos) and unofficial (like custom PCBs or the Raspberry Pi Pico). During startup MobiFlight goes through a process of identifying connected boards, determining whether they are supported, verifying the installed and MobiFlight firmware. This wiki explains how that process works.

## How supported boards are defined

Supported boards are defined using `board.json` definition files located in the `Boards/` folder of the MobiFlight installation. Every supported board must have a corresponding `board.json` file to get detected by MobiFlight.

The board definition file includes a range of information about the board, including how to identify the board via USB VID/PID, how to flash it (if flashing is supported), the available pins, etc. The complete set of options is described in the [mfboard.schema.json](https://github.dev/MobiFlight/MobiFlight-Connector/blob/0b1ecfff66ee3e083a1516db478a3215f8da9f91/Boards/mfboard.schema.json#L1).

The list of supported boards is loaded by [BoardDefintions.cs](https://github.dev/MobiFlight/MobiFlight-Connector/blob/0b1ecfff66ee3e083a1516db478a3215f8da9f91/MobiFlight/BoardDefinitions.cs#L1) and the boards themselves are exposed via [Board objects](https://github.dev/MobiFlight/MobiFlight-Connector/blob/0b1ecfff66ee3e083a1516db478a3215f8da9f91/MobiFlight/Board.cs#L1).

## How boards are handled during startup

## Step 1: Identifying boards that might be supported

MobiFlight uses WMI to request all connected COM ports. It then iterates over each COM port and checks to see whether the VID/PID for the device connected to the port is listed in one or more board definition files. For a board to be considered at this point its VID/PID *must* match against a VID/PID in at least one board definition file. If it matches against more than one board definition file the first matching file is used (this happens to be alphabetically by board definition file name).

This process is done in [MobiFlightCache.cs:getSupportedPorts()](https://github.dev/MobiFlight/MobiFlight-Connector/blob/0b1ecfff66ee3e083a1516db478a3215f8da9f91/MobiFlight/MobiFlightCache.cs#L117). The function contains copious comments to explain in detail what is going on.

This is done in MobiFlightCache.cs:getSupportedPorts().

## Step 2: Testing to see if the firmware is already installed

After matching the 