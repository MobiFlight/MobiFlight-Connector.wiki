> [!CAUTION]
> This tutorial is obsolete. See the [updated documentation](https://docs.mobiflight.com/devices/seven-segment-display/) to learn how to use 7-segment displays with MobiFlight.

<div class="col-md-8 col-xs-12">
<div class="ce_text">

<h2>Let's go</h2>

<p>In this tutorial you'll connect a 7 segment display module to your Arduino Mega board.</p>
<p>The display module must be based on a Max7219 chip - only these can be controlled by the MobiFlight Connector Software.</p>
<p>The 7 segment displays are configured in such a way that the display the currently set COM1 frequency of your flight simulator. Therefore you use the according FSUIPC offset. The values have to be transformed a little bit - but you'll see this later explained in the tutorial.</p>
<p>First, the electronic connection of the 7 segment display module is explained. Then the configuration of the MobiFlight connector software is shown step by step.</p>
</div>

<div class="ce_text" id="Das_brauchst_Du_für_dieses_Tutorial">

<h2>This is what you need for the tutorial</h2>

<p>The following things are needed to go through this tutorial:</p>
<ul>
<li>Most current version of MobiFlight Connector</li>
<li>A Arduino Mega 2560 with most current MobiFlight Firmware</li>
<li>A display module with MAX7219-Chip, e.g. look at eBay for "max7219 tube module" - you gonna find modules for very cheap price.</li>
</ul>
<p>My module looks like this:</p>
<p><img src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/max7219-led-tube.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/max7219-led-tube.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/max7219-led-tube.png" class="img-responsive" height="89" width="484"></p>
</div>

<h2 class="ce_headline" id="Connection_of_7_Segment_Display_module_at_Arduino_Mega">Connection of 7 Segment Display module at Arduino Mega</h2>

<div class="ce_text">

<p>The connection of the module at the pins of your Arduino Mega board can be as follows:</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/arduino-led-segment-connection.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/arduino-led-segment-connection.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/arduino-led-segment-connection.png" height="247" width="941"></p>
<p>You can see in the picture that the module requires:</p>
<ul>
<li>A power supply via a 5V pin at your Arduino (e.g. on top of pin 22)</li>
<li>A connection to GND</li>
<li>Three control lines<br>
<ul>
<li>DATA IN (DIN) - Orange, an arbitrary digital pin on your Arduino.</li>
<li>CHIP SELECT (CS) - Green, an arbitrary digital pin on your Arduino</li>
<li>CLOCK (CLK) - Grey, an arbitrary digital pin on your Arduino</li>
</ul>
</li>
</ul>
<p> <b>DO NOT USE PIN D13</B> for any of the lines as it is known to cause issues with MAX2719s.</p>
<p>The labels<strong> DIN</strong>, <strong>CS</strong> and <strong>CLK</strong> will show up later in the configuration dialog of the MobiFlight Connector. The correct assignment of each of these is fundamental for getting things working as expected.</p>
<p></p>
</div>

<h2 class="ce_headline" id="Configuration_of_MF_Connector">Configuration of MobiFlight Connector</h2>

<div class="ce_text">

<p>When you open MobiFlight Connector you'll see an overview of your current configuration. In this example we assume it is empty because nothing has been configured yet.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-011.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-011.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-011.png" height="349" width="591"></p>
<p>First you must open the settings dialog, because we want to configure the MobiFlight board. It must know that on some of it's pins the display module is connected.</p>
<p>Let's go there <strong>Extras &gt; Einstellungen &gt; MobiFlight Modules-Tab.</strong></p>
<p>You select your module from the tree view on the left side of the tab.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-001.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-001.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-001.png" height="466" width="591"></p>
<p>There are different actions available in the toolbar below the tree view. To add a 7 segment display module you click on <strong>"New Device" &gt; "Led 7-Segment".</strong></p>
<p>A 7 segment display module has been added to your arduino module configuration.</p>
<p>On the right you define additional settings depending on the type of device that you add.</p>
<p>For a 7 segment display module there are quite some:</p>
<ul>
<li>DIN - Pin control line DATA IN - in the tutorial we use pin 22</li>
<li>CS - Pin for control line CHIP SELECT - in the tutorial we use pin 24</li>
<li>CLK - Pin for control line CLOCK - in the tutorial we use pin 26</li>
<li>Num - Number of modules that are daisy chained (up to 8 modules possible)</li>
<li>Globale Brightness - you can set the intensity of brightness of your led module from low to high</li>
<li>Name - you can set a name here which is later used in the configuration dialogues. Use a meaningful name here and it will be easier for you later (see later in this tutorial). In the tutorial we use "COM1Display"</li>
</ul>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-005.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-005.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-005.png" height="466" width="591"></p>
<p>There is one step left - we have to upload the new configuration to your board. Therefore click on the <strong>upload</strong>-button on the very left of the toolbar.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-010.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-010.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-010.png" height="470" width="591"></p>
<p>A message will show up that indicates whether the upload has been successful or not. In the positive case, now your MobiFlight will remember that we have a 7 segment display module connected - even if you restart it or power off.</p>
<p>Close the Settings dialog now by clicking on OK-button. You will return to the configuration overview - which still is empty.</p>
<p>Now you create a new configuration for the active frequency COM1 display of your radio stack.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-012.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-012.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-012.png" height="347" width="591"></p>
<p>First, you assign a name to the new config entry by double-clicking on an empty row and typing it the name via the keyboard. In the tutorial you assign "COM1 Active".</p>
<p>Clock on the ...-Button at the end of the row.</p>
<p>The Config Wizard dialog shows up.</p>
<p>From the list of the available presets, choose the according one "Radio - COM1 Active Freq"</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-013.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-013.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-013.png" height="505" width="591"></p>
<p>Click on "use"-Button next to the DropDown-Field.</p>
<p>"Automagically" all settings regarding the FSUIPC offset are filled in correctly. Alternatively you can look up the settings in the FSUIPC Offset documentation</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-014.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-014.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-014.png" height="476" width="591"></p>
<p>Change to the Display-Tab by clicking on it.</p>
<p>Choose your module from the list in the "display type" section</p>
<p>Choose "Display Module" as type.</p>
<p>The specific display settings automatically show up below.</p>
<p>Choose the correct "COM1Display" from the list. All the other settings have been pre-filled by the preset. You don't have to change anything here.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-016.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-016.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/7segment/7-segment-display-016.png" height="474" width="591"></p>
</div>

<h2 class="ce_headline" id="Test_it">Test it!</h2>

<div class="ce_text">

<p>Let's check if everything works so far - press the "test"-button.</p>
<p>Your 7 segment display module should display the numbers "123.45"</p>
<p>If none of your segments turn on then maybe you have mixed up the wiring. Check each control line again and verify that it is connected to the correct pins. It's easy to confuse order or pin number, believe me!</p>
<p>If your displays work correctly press the Stop-Button.</p>
<p>Close the ConfigWizard-Dialog by clicking the OK-Button.</p>
<p>Start your preferred flight simulator, e.g. FSX or x-plane.</p>
<p>Load and start your preferred flight.</p>
<p>Wait a moment until the connection between the MobiFlight Connector and FSUIPC has been established. This is indicated by a green symbol in the status bar of MobiFlight Connector.</p>
<p>Now run MobiFlight Connector by clicking the start-button from the upper toolbar.</p>
<p>Your 7 segment display module should now display the currently set COM1-value.</p>
<p>Change the value through your simulator. Watch the displays - WOW! incrediblly fast how the values stay in sync, isn't it?</p>
<h3>Congratulations!</h3>
<p>With a few steps and within a couple of minutes you have built your own radio frequency display for your flight simulator. That was really easy! Try out to do the same for the standby frequency and configure a switch to toggle between active and standby.</p>
<p><a href="http://www.mobiflight.de/forum.html">Tell us on the forum</a> about your progress on your project and <a href="en/tutorials.html">check the other tutorials from the tutorials section</a>.</p>
<p></p>
</div>

</div>