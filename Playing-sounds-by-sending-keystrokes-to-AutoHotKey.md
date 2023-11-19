MobiFlight does not support playing sound effects directly, but it is possible to use another very useful piece of open source software to do this.

[AutoHotKey](https://www.autohotkey.com/) lets you define "hotkeys" like Shift-F12 to perform tasks, like, among other things, to play sounds. The software has a lot of features to automate your computer, and many of them are potentially useful in a home cockpit / simulator setup, so please consult the [Autohotkey documentation](https://www.autohotkey.com/docs/) if you want to learn more. But for now, lets continue and define our "play sound" script.

After you have installed AutoHotKey, it does not have a "user interface" per se, but you can create a text file with a .ahk extension with a text editor (please be aware Notepad is very insistent on saving every file with a .txt extension, so you want to View > Show > File name extensions on Windows Explorer to see that your file is whatever.ahk, and not whatever.ahk.txt, so it will be correctly associated with AutoHotKey.

Right click and select "Open" with AutoHotKey (you can see the icon here in the menu to confirm it is associated correctly)

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/2587818/9d072c6a-8032-4777-bb71-cf8382e76d8f)

Here's a quick script to play a sound when a given (Shift-F12) keyboard input is detected:

```
#Requires AutoHotkey v2.0
~+F12::SoundPlay, C:\vPilot\Sounds\SelCal.wav
return
```

The specifics of this can be found in documentation, but save this to a file like `mobiflight-sounds.ahk` and open it by double clicking it or selecting Open from the menu. Now test Shift-F12 and the sound should play. You naturally need to substitute the full path to the wav to something that exists in your computer. If the sound plays, we can create the keyboard send event in MobiFlight like this:

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/2587818/9a2da7d6-d192-422b-8834-9d036436e6dc)

As our synthetic keyboard input is not intended to MSFS2020, but rather to AutoHotKey, we don't need to worry about the limitation of MSFS to not see programmatically generated keyboard input, and the event should work.

Happy flying!
