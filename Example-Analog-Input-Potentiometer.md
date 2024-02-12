WORK IN PROGRESS - SORRY

# Analog Input Potentiometer
MobiFlight 8.3.0 introduced support for analog input (potentiometers).  This allows us to use potentiometers to send axis type inputs to the simulator like flaps, elevator, rudder, aileron, trims, throttle, sound volume controls, lighting brightness controls, etc.

## Schematic

![image](https://user-images.githubusercontent.com/86563553/220961244-9f572d05-429f-48a6-80d6-7dd0a0bbc887.png)

![image](https://user-images.githubusercontent.com/86563553/220971937-8bf6431c-0260-403e-b5b8-74eba02e13ef.png)

## Device configuration
On this example, the picture is for a Uno board, but any supported board will work.<BR/>
![](https://connectoo.fr/mf/tuto-pot2.png)
Create the device config in Mobiflight Modules.  

Pin Setting: Define the analog pin you connected the potentiometer, as per the wiring diagram above.

Sensitivity: This sets the minimum threshold for a change in the potentiometer reading to be considered as a new reading.  Set this initially to about 5.  You may need to adjust later, if you find your potentiometer is too sensitive.  

Upload your new config to the board and exit Mobiflight Modules by pressing OK.

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/86563553/f1e2c4f6-e5d7-4d09-b73e-09d447e48097)

## MobiFlight configuration
Add new input on MobiFlight and edit it.<BR />
![](https://connectoo.fr/mf/tuto-pot4.png)
![](https://connectoo.fr/mf/tuto-pot5.png)
<BR />
On this example i will store the value to New MF variables, named "test" has a number.<BR />
The value of the potentiometer is between 0 and 1023, and you need to use "@" to get the potentiometer value.<BR />
## Create an output to test
![](https://connectoo.fr/mf/tuto-pot6.png)
![](https://connectoo.fr/mf/tuto-pot7.png)
<BR />
Choose "Mobiflight Variable", and set the name "test" has a number.<BR />
## Testing that your potentiometer works
Activate Mobiflight logging mode in Extras Menu, Settings.  A new log window will open in the lower part of the Mobiflight main window.  Without pressing Run, move the potentiometer knob.  All the potentiometer movements should be registered indicating your potentiometer is ready for configuration with any simulator events.  If you can't see the movements, then you probably need to check your wiring and make sure the pin used in the arduino is an analog capable pin<BR />
![](https://connectoo.fr/mf/tuto-pot8.png)<BR/>
Now you can "RUN", and turn the potentiometer, the output value store to "test" should change from 0 to 1023.  If you are not using the full rotation range of your potentiometer, the actual operating range may be a subset of the full range.  Often times, potentiometers may not go to zero turned down to minimum but stay at around 13-20 as the minimum.  You will need to know what the actual operating range is later on, when configuring the input config in Mobiflight, so please take note of the actual operating range as seen in the Mobiflight log entries.



