# When something does not work

#### When things do not work, it is good to take a practical approach to debugging, checking one thing at a time.

## 1. Check that your arduino is recognized.

This is indicated by a green checkmark on the MobiFlight Connector window statusbar, and it will be listed in the small menu. 

![image](https://user-images.githubusercontent.com/2587818/136198984-ac4deef9-3b63-4097-830a-e1429e1a4fa1.png)

If you do not see this, your Arduino is not recognized. See [Arduino modules documentation](https://www.mobiflight.com/en/documentation/module.html) - many of the Chinese clones require that you install the CH340 serial port driver. This is also covered in the above.

## 2. Check that your button / encoder is wired correctly and works.

This is done by enabling the Debugging log. (Extras -> Settings - select logging with log level of "Debug") This will show all button presses and releases and other arduino pin events on the Mobiflight window.

If your button or switch does not do any event here, nothing is being sent to the simulator because MobiFlight does not see your switch or button. Make sure you connect things properly and that the wire connections are secure.

## 3. Check that your sim connection works.

You should also have a green checkmark for Simconnect when simulator is running. IF you use MSFS2020, you do not need anything else as MobiFlight uses the built in Simconnect interface on MSFS2020. If you use FSX or X-plane you do need FSUIPC or XPUIPC for the connection, respectively.

Try with a simple config item like parking brake first.

## 4. Many add-on aircraft, especially the popular FBW A320 add-on change frequently

..and many of the events unfortunately also change over time, so when you get started with MobiFlight, start with something simple first so you know that one works first.

