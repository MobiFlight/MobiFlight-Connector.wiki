# Reset a module to factory
## Install Emergency-tools
First you need to download <a href="https://connectoo.fr/mf/emergency-tools.zip">Emergency-tools</a>

Extract the ZIP archive to your MobiFlight folder like the screenshot below

![](https://github.com/Mobiflight/MobiFlight-Connector/blob/main/wiki/images/module-reset-to-factory-1.png?raw=true)

## Close MobiFlight
Before, you need to close MobiFlight, be sure is not running on background, and unplug all modules.<BR />
## Pro Micro Special Step
If you have a pro micro, before plug the module, you need to add a wire on RST and GND pin, to force the module on bootloader mod.<BR />
![](https://github.com/Mobiflight/MobiFlight-Connector/blob/main/wiki/images/module-reset-to-factory-5.png?raw=true)
## Plug module and identify COM port number

Plug the module that you want to erase, and unplugg all others to avoid mistakes.<BR />
You need to identify the COM serial port number on your windows devices manager.<BR />
To open directly the devices manager you can execute "devmgmt.msc".<BR />
Identify the COM port number like the screenshot below:<BR />

![](https://github.com/Mobiflight/MobiFlight-Connector/blob/main/wiki/images/module-reset-to-factory-2.png?raw=true)

For this example our module use the COM8 serial port, so the port number is "8".<BR />
If you have more than 1 serial COM port, becarefull to choose the right one, you can unplug your module to be sure, if you unplug your module the COM port will be disappear.

## Reset module to factory default

On "emergency-tools" folder you can find 3 commands scripts, use the right script accordingly to the list below:<BR />
* Mega 2560 R3 --> mega_reset_to_factory.cmd
* Mega Pro Mini --> mega_reset_to_factory.cmd
* Arduino Pro Micro --> micro_reset_to_factory.cmd
* Arduino Uno --> NOT TESTED YET

Start the script and type the number COM port use by your module (Only the number).<BR />
![](https://github.com/Mobiflight/MobiFlight-Connector/blob/main/wiki/images/module-reset-to-factory-3.png?raw=true)
The script start to erase EEPROM memory and FLASH memory (Not boot memory).
![](https://github.com/Mobiflight/MobiFlight-Connector/blob/main/wiki/images/module-reset-to-factory-4.png?raw=true)
That it you can unplug your module, is reset to factory default.
