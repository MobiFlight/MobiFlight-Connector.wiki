MobiFlight can also work with your Joysticks and you can assign MobiFlight actions to buttons, axis and hat switches.
Joysticks are listed as individual "Modules" next to any connected MobiFlight Board in the Input Config Wizard.

Joystick Inputs are only processed while MobiFlight is in "Run"-mode.

When a joystick is disconnected during MobiFlight execution, MobiFlight will remove the Joystick from the internal list of devices for the rest of the
MobiFlight session. You will have to restart MobiFlight to pick up any newly connected or re-connected Joystick.

## Joystick Buttons
MobiFlight treats Joystick similar to regular [MobiFlight Buttons](https://github.com/MobiFlight/MobiFlight-Connector/wiki/Input-and-Output-devices#buttons-and-switches). This means that you can assign any MobiFlight action to either "OnPress" and "OnRelease" event.

## Joystick Axis
MobiFlight treats Joystick similar to regular MobiFlight [Analog Inputs](https://github.com/MobiFlight/MobiFlight-Connector/wiki/Input-and-Output-devices#analog-inputs). This means that you can assign any MobiFlight action to the "OnChange" event. You can reference the current axis reading as "@".

## Joystick Hat Switch
MobiFlight treats a hat switch like 8 individual buttons, one button for each direction:
* Up (↑)
* Up Right (↗)
* Right (→)
* Down Right (↘)
* Down (↓)
* Down Left (↙)
* Left (←)
* Up Left (↖)

Each direction is available from the device drop down menu and you can assign individual actions for "OnPress" and "OnRelease". 