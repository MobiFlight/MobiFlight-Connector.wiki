### NEW CUSTOM INPUT CODE BOX (SECTION UNDER CONSTRUCTION)

Beginning with Mobiflight version 8.2.0.7 (Beta), a new Action Type was introduced in the Inputs Config Wizard: **"Custom Input"**. This feature provides a code box where the user is free to define whatever code he wishes to run in the simulator.  This is a very powerful tool that allows us to basically specify any valid RPN code for input execution, in combination with config references and preconditions.  

![image](https://user-images.githubusercontent.com/86563553/127091344-4946a1ec-4669-4ebb-a9bf-79da0ce041d8.png)

In this config example, an analog potentiometer is used as input device.  The analog position of the pot is read and adjusted to a range of 0-16383, and then sent to a K: event to set the position of the airplane spoilers.  The value is converted to percent and stored in a user L: variable that can then be displayed as an output.

NOTES ON THE NEW FEATURE:
* The input event trigger can be a button, an encoder, or the new analog type (pots)
* Instead of calling an event name in events.txt, the code in the box is sent directly for execution
* No event name is needed
* The code is limited to a maximum of 255 characters
* The code can have line feeds to improve readability. 
* Config references can be included using their respective placeholders
* Opens the possibility to send parameters to SET type events, e.g. `@ (>K:SPOILERS_SET)`
* All the code entered in the Custom Input box is stored in the MF mcc file

The implications can be significant for users that may want to test new events or code.  
* Writing code in events.user.txt can still be done and works as before, but it is not really necessary anymore.  
* The code in Custom Input is managed by Mobiflight and sent for execution to MSFS2020, whenever it is required.  
* Neither the simulator, nor the MF WASM module need to have prior knowledge of this code, in order for it to be executed.  
* This implies that testing new code with the Custom Input box does not require you to restart the simulator, nor use the "touch" command anymore.