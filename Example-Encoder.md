## How to setup an encoder with SimConnect events in Mobiflight
WORK IN PROGRESS --- COME BACK LATER

A digital rotary encoder or simply "encoder" is used quite often in building simulator panels.  For example, encoders are very often used in autopilot panels for the knobs to control the settings for altitude, heading, speed and vertical speed.  They can be used in substitution of potentiometers in controlling the cabin and panel light dimmers and also in radio panels to tune the COM and NAV frequencies.

![image](https://user-images.githubusercontent.com/86563553/141524258-c9756daa-9ed6-428d-8612-5202bb1ac298.png)

Photo of commonly used EC11 encoders

### Connecting an encoder to your arduino board

An encoder typically has three pins marked in the picture below as A, B and G for the encoding function, plus two more pins, marked P1 and P2, for the push button function.  

![image](https://user-images.githubusercontent.com/86563553/141525612-61c9361e-930b-43fd-9423-aaa308d99632.png)

Pins A and B are connected to any two digital pins in your arduino, while pin G is connected to the common ground.  For the encoder push button function, one of the pins either P1 or P2 is connected to one arduino digital pin, while the other is connected to common ground, the same as pin G. Make note of which arduino pins you have used, you will need this information later.

![image](https://user-images.githubusercontent.com/86563553/141526892-29c4f681-1d4d-4d87-a22e-e9809e510510.png)

### Create the encoder device configuration

We assume you already uploaded the Mobiflight firmware to your arduino board.  Open Mobiflight Connector and go to Mobiflight Modules

![image](https://user-images.githubusercontent.com/86563553/141527783-e7fc7c53-4e40-4943-a143-f52f5ee6af0a.png)

Your Mobiflight module should appear in the list of boards detected.  If not, you need to verify your steps and confirm your board is recognized by Mobiflight before continuing.  If your board appears on the list, select this board and press the "Add Device" button at the bottom of the dialog and select "Encoder" from the dropdown list. 

![image](https://user-images.githubusercontent.com/86563553/141530026-03f8f616-e366-40fb-b341-a621b221bf62.png)

You should now see a new device on the list of devices for your board with the name "Encoder" with this configuration window

![image](https://user-images.githubusercontent.com/86563553/141530506-885f8126-496b-4abd-8d41-cef08130e067.png)

Enter the pin numbers where you connected the encoder to your arduino board.  Pin A for the Left Pin and Pin B for the Right Pin.  Don't worry too much about this assignment.  If your Mobiflight later reports that your encoder is rotating to the reverse direction that you actually turn it, you just need to reverse the pin assignments in this configuration.

Save your configuration in the board mfmc file and also upload the new configuration to your board by pressing the upload config button.





 