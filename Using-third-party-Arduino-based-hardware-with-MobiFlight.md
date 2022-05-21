<h2>WARNING:</h2>

<p>
There is a chance you could stop your hardware working by changing the firmware.<br>
You are doing the following procedures at your own risk.<br>
<b>Before you start</b>, ensure you can reload the manufacturers firmware.<br>
</p>

<h2>RealSimGear GNS530 Example</h2>

<p>This is an example using the RealSimGear GNS530, which uses an Arduino Mega internally.<br>
RealSimGear is a registered trademark of RealSimGear Inc.</p>

<p>The GNS530 was detected by MobiFlight during start up.
With the name Default and the type of Arduino Mega 2560.</p>

![GNS530 not recognised](https://user-images.githubusercontent.com/24565002/169653546-6fbd5a42-b154-4598-8dee-e6ccaa96ef54.PNG)

<p>The board was flashed with the MobiFlight firmware without any issues.<br>
A button device was added to each digital pin, using the name of the pin.</p>

<p>Arduino Mega configuration file with all digital pins set as inputs.<br></p>

[All.Inputs.mfmc renamed as a txt file](https://github.com/MobiFlight/MobiFlight-Connector/files/8747701/All.Inputs.mfmc.txt)

<p>All inputs file loaded into MobiFlight</p>

![All inputs](https://user-images.githubusercontent.com/24565002/169653537-1056b910-a1e3-4536-84d5-26b93fce6e2d.PNG)

<p>MobiFlight needs to be running Offline with Logging set to Debug.
Clicking on Extras, Settings on the menu allows you to set:</p>
<ul>
<li>Logging <b>enabled</b></li>
<li>Log Level <b>Debug</b></li>
<li>Offline Mode <b>enabled</b></li>
</ul>

![MF settings](https://user-images.githubusercontent.com/24565002/169653545-6a80fcb7-6371-440b-9110-ae387abd55f0.PNG)

<p>When each button is pressed on the RealSimGear GNS530, you will see which pin is activated in the Debug Window at the bottom of the MobiFlight program.<br>
Here you can see buttons 32 through to 37 were pressed.</p>

![Debug output](https://user-images.githubusercontent.com/24565002/169653538-3dcebde8-f82d-4e64-bf87-f9ba80e06b0c.PNG)

<p>The rotary encoders appear as a double button press.<br>
Here an encoder is connected to pins 52 and 53.</p>

![Debug output of an encoder](https://user-images.githubusercontent.com/24565002/169653540-89e47508-9364-43c8-9a7b-4994857e4d6b.PNG)

<p>Once you know which pin is connected to which button, you can make a new module configuration.</p>

![GNS530 button config](https://user-images.githubusercontent.com/24565002/169653535-fd79a120-f2fd-40a5-a7ac-746b9f8b9f76.PNG)


<p>You can test your configuration by checking the output of the Debug window and pressing the buttons.</p>

![Debug output of GNS530 buttons](https://user-images.githubusercontent.com/24565002/169653539-0d153255-1641-44ab-b4ce-4b750076785f.PNG)

<p>The Input Config can now be created.</p>

![Input config](https://user-images.githubusercontent.com/24565002/169653544-47f0ff0c-c623-40ab-9f8a-fe6cd5aa955a.PNG)

<p>Remember to switch of debugging and offline mode when you have finished</p>

 
<h2>Reloading the RealSimGear firmware in Windows.</h2>

<p>The firmware files can be downloaded from the Firmware section of this page.</p>
<p><a href="https://help.realsimgear.com/en/articles/3090794-just-the-downloads">RealSimGear Firmware download page</a></p>

<p>Ensure MobiFlight is not running, even in the system tray.<br>
Otherwise MobiFlight could block access to the serial port.</p>

<p>The RealSimGear Firmware Update Utility does not recognise the GNS530 with the MobiFlight firmware loaded.</p>

![Firmware not recognised](https://user-images.githubusercontent.com/24565002/169653541-68fd4644-6fa0-4ba9-96f3-7c544eeb14fc.PNG)

<p>Therefore we need to reload the firmware using the <b>avrdude</b> utility.<br>
From a command prompt run this command, with -PCOM1 for com port 1 or in this example com port 4 with -PCOM4 at the end of the command line.<p>

```
"C:\Program Files (x86)\RealSimGear Firmware Utility\Data\Loader\avrdude" -C “C:\Program Files (x86)\RealSimGear Firmware Utility\Data\Loader\avrdude.conf” -v -pATmega2560 -cwiring -b115200 -D -Uflash:w:"C:\Program Files (x86)\RealSimGear Firmware Utility\Data\RSG Firmware\Binary\RealSimGear-Arduino-3.2.4-GNS530.ino.mega.hex":i -PCOM4
```

<p>The output should be like this.</p>

![Flashing the GNS530](https://user-images.githubusercontent.com/24565002/169653543-e92dd674-39b2-44cc-bc88-407f16394cf6.PNG)

<p>The GNS530 will now be recognised by the RealSimGear Firmware Update Utility.</p>

![GNS 530 firmware is recognised](https://user-images.githubusercontent.com/24565002/169653542-770078a7-bf7e-49e7-82b2-3bc3c6b86ba2.PNG)

<p>The GNS530 will now work with the RealSimGear software as before.</p>

