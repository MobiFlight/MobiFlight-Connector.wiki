# Reset a module

In the case that you wanted to convert your MobiFlight board back to the standard Arduino (or other compatible board), there is a built-in option for that in MobiFlight > Settings > MobiFlight Module (Tab)

![mobiflight-reset-board](https://user-images.githubusercontent.com/86157512/232160889-638b0f9d-4538-47ad-8aab-4c4f66ee4864.gif)

The procedure will upload a new sketch which:
* erases your EEPROM once
* behaves like the standard "Blink"-sketch that usually was on your Arduino board when it came from the factory.

