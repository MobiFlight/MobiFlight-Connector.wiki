<div class="col-md-8 col-xs-12">
<div class="ce_text">

<h2>Let's start</h2>

<p>In this tutorial you connect a LED at the Arduino Mega. The LED is configured in such a way that it is in sync with the status of your parking brake. We therefore use the appropriate FSUIPC offset. The LED shines if the parking brake is set and turns off the moment you release the brake.</p>
<p>Sounds like fun? It is! First the electronical connection of the LED is explained. Then you'll learn step by step how to configure the MobiFlight Connector software.</p>
</div>

<h2 class="ce_headline" id="Connect_LED_at_the_Arduino_Mega">Connect LED at the Arduino Mega</h2>

<div class="ce_text">

<p>Connect the LED directly at one of the pins of your Arduino Mega.</p>
<p>It is preferred to use a resistor within this connection. The voltage of the Mega's pin is 5V as stated in the data sheet. As you can see in the schematic view, the two pins at the bottom of the pins socket is marked as "GND" - pin 54 and 55. So we use one of these pins for our GND connection.</p>
<p>Take care that you properly connect the anode of the LED together with the resistor at pin 22 and the cathode with GND.</p>
<p><img src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/led-example.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/led-example.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/led-example.png" height="249" width="800"></p>
</div>

<h2 class="ce_headline" id="Configuration_of_MF_Connector">Configuration of MF Connector</h2>

<div class="ce_text">

<p>When you open MobiFlight Connector you'll see an overview of your current configuration. In this example we assume it is empty because nothing has been configured yet.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step1-open-mfconnector.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step1-open-mfconnector.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step1-open-mfconnector.png" height="345" width="588"></p>
<p>First you must open the settings dialog, because we want to configure the MobiFlight board. It has to know that at one of it's pins an LED is connected.</p>
<p>Let's go there by clicking <strong>Extras &gt; Settings &gt; MobiFlight Modules-Tab</strong></p>
<p>On the left, choose the desired MobiFlight board in the tree view - there might be more than depending on how many boards are connected.</p>
<p>In the toolbar below, there are different buttons to perform different actions. To add a new device like a LED, click at <strong>Add Device &gt; LED / Output.</strong></p>
<p>Now a LED has been added to your MobiFlight module. You can see an icon that represents the LED.</p>
<p>On the right you define additional settings depending on the type of device that you add.</p>
<p>When using a LED there are only two options available</p>
<ul>
<li>Pin - refers to the pin's number as marked on the Arduino Board.</li>
<li>Name - you can set a name here which is used later in the tool when you assign a function of your flight sim. Use a good name which makes it easy for you to find it again. In the example we stick with the default "Output"</li>
</ul>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step0-upload.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step0-upload.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step0-upload.png" height="403" width="397"></p>
<p>There is one step left - we have to upload the new configuration to your board. Therefore click on the <strong>upload</strong>-button on the very left of the toolbar.</p>
<p>A message will show up that indicates whether the upload has been successful or not. In the positive case, now your MobiFlight will remember that on Pin 22 a LED is connnected - even if you restart it or power off.</p>
<p>Close the Settings dialog now by clicking on OK-button. You will return to the configuration overview - which still is empty.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step2-add-config.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step2-add-config.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step2-add-config.png" height="345" width="588"></p>
<p>Let's create the actual configuration for the parking brake state.</p>
<p>First, you assign a name to the new config entry by double-clicking on an empty row and typing it the name via the keyboard.</p>
<p>Click the ...-Button at the end of the row to enter the "Config Wizard"-dialog.</p>
<p>The "Config Wizard" shows up.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step3-use-preset.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step3-use-preset.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step3-use-preset.png" height="477" width="350"></p>
<p>To make it easy, use one of the predefined presets from the preset list.<br>Look for "General - Parking Brake", select it and confirm with the "use"-Button next to the drop down field.</p>
<p>"Automagically" all settings regarding the FSUIPC offset are filled correctly.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step3-use-preset-confirm.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step3-use-preset-confirm.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step3-use-preset-confirm.png" height="477" width="350"></p>
<p>Go to the "Display"-Tab</p>
<p>Choose your module from the list in the "display type" section</p>
<p>Choose "Pin" for the "Type" setting.</p>
<p>The settings will change accordingly.</p>
<p>Now from there select you your "Output"-Pin from the DropDown box labeled "Pin"</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step3-config-display.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step3-config-display.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/led/step3-config-display.png" height="477" width="350"></p>
<p>Push the Test-button to confirm that everything works as expected.</p>
<p>You LED should turn on.</p>
<p>If your LED does not turn on, verify that you have it connected properly and that polarity is correct, too. It's easy to confuse anode with cathode - I can tell ;)</p>
<p>If the LED shines, click the Stop-Button. The LED turns off.</p>
<p>Close the config wizard by clicking the OK-Button.</p>
<p>Start your flight sim, for example Microsoft Flight Simulator X.</p>
<p>Start your flight.</p>
<p>Wait a moment until MobiFlight Connector has established a connection with FSUIPC. You can see the status in the status bar at the bottom of MobiFlight Connector.</p>
<p>Once your flight is loaded and FSUIPC connection has been established, start the MobiFlight Connector.<br>Click on the start button from the toolbar (the green triangle)</p>
<p>The LED should immediately turn on because the default flight normally has the parking brake set.</p>
<p>Toggle the state of the parking brake - you'll see the LED turning on and off accordingly!</p>
<h3>Congratulations!</h3>
<p>Hey, you got it right - the first experiment with the MobiFlight solution has been successful! Try out other configurations or head over to the next tutorial, where you connect a button to toggle the state of the parking brake.</p>
<p>Tell us in the <a href="forum.html">Forum</a> about your progress and your projects!</p>
<p>If you have trouble with this tutorial, start from the beginning again or ask for help on the <a href="forum.html">forum</a> also - the MobiFlight community will try to help you.</p>
<p></p>
</div>

</div>