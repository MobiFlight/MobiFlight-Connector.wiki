# # **This tutorial is now obsolete. To add custom code select the _Microsoft Flight Simulator 2020_ event type and then check the _Show Preset Code_ box to get a text field to enter your custom code.** 

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/9524118/605cfefd-33d4-4190-bd38-b6d272d665cc)

* The code can have line feeds to improve readability. 
* Config references can be included using their respective placeholders
* Opens the possibility to send parameters to SET type events, e.g. `@ (>K:SPOILERS_SET)`
* All the code entered in the Custom Input box is stored in the Mobiflight mcc file
* Mobiflight will replace the placeholders @, #, ! with their respective config reference values, but keep in mind the code itself is sent to be executed by the MSFS2020 simulator. 
* All code needs to comply with RPN syntax rules