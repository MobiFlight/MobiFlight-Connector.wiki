> [!CAUTION]
> This tutorial is obsolete. See the [updated documentation](https://docs.mobiflight.com/devices/servo/) to learn how to use servos with MobiFlight.

<div class="col-md-8 col-xs-12">
<div class="ce_text">

<h2>Ok - let's start!</h2>

<p>In this tutorial you will connect a simple and cheap servo motor to a Arduino Mega 2560.</p>
<p class="alert alert-info">The MobiFlight firmware has been tested with really cheap servos with a rotation of 180 degrees that are intended for rc models. You can get them for a low price at eBay and so.</p>
<p>You will configure the servo motor with the help of MobiFlight Connector in such a way that the current motor's position is in sync with the current flaps' position in your flight sim. You'll use the adequate FSUIPC offset to achieve that.</p>
<p>First, you'll learn how to connect the servo motor to the MobiFlight Board. Second, the configuration in the MobiFlight Connector Application is explained step by step.</p>
<p>The tutorial takes approximately 10 minutes.</p>
</div>

<div class="ce_text" id="Das_brauchst_Du_für_dieses_Tutorial">

<h2>This is what you need for the tutorial</h2>

<p>The following items are needed to complete this tutorial by yourself:</p>
<ul>
<li>Current version of MobiFlight Connector (min. 6.0.0)</li>
<li>A Arduino Mega 2560 mit aufgespielter MobiFlight Firmware - or say a MobiFlight Board :)</li>
<li>A 5V Servo Motor with 180° degrees of rotate from rc model area. If you search for "servo motor micro" on eBay it is likely that you find the exact same ones as I own for very low price.</li>
</ul>
</div>

<h2 class="ce_headline" id="Anschluss_der_LED_am_Beispiel_Arduino_Mega">Connect Servo Motor to Arduino Mega</h2>

<div class="ce_text">

<p>The connection of a servo motor can be directly to the pins of your Arduino Mega:</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-connection.jpg" alt="Verbindung Servo Motor mit Arduino für MobiFlight Konfiguration" title="Verbindung Servo Motor mit Arduino für MobiFlight Konfiguration" height="359" width="779"></p>
<p>As you can see in the picture, the servo needs the following connections</p>
<ul>
<li>red - A voltage supply 5V via pin at your Arduino Mega (e.g. on top of pin22)</li>
<li>black - a GND connection</li>
<li>yellow - the control line, which can be any digital pin of your Arduino, in the picture it is pin2</li>
</ul>
<p>I recommend to use the PWM capable pins from 2-12 - maybe I can optimize the control through these pins in the future. However, currently it does not make any difference - you can use any of the digital pins PWM or not.</p>
</div>

<h2 class="ce_headline" id="Konfiguration_im_MF_Connector">Configuration of MF Connector</h2>

<div class="ce_text">

<p class="alert alert-info">The images in this tutorial are taken from the german version - I am pretty sure you can find the corresponding items in your english interface. Thanks for your understanding.</p>
<p>After starting the MobiFlight Connector, you'll see an overview of your current configuration. In this example it is empty, because nothing has been defined, yet.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-02.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-02.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-02.png" height="348" width="591"></p>
<p>Now you open the Settings Dialog, because you have to configure your MobiFlight first. You must tell it on which pin your servo is connected.</p>
<p>Hence, choose Extras &gt; Settings &gt; MobiFlight Modules-Tab </p>
<p>Choose your desired MobiFlight Board in tree view on the left.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-06.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-06.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-06.png" height="470" width="594"></p>
<p>There are several different actions available in the below the tree view. For adding a servo click on New Device &gt; Servo. As you can see in the image, there is also a context menu available where you can choose the same option from.</p>
<p>Now a servo motor has been added to your arduino based MobiFlight Board.</p>
<p>On the right side of the tab, you now provide some additional information - these vary for the different device types.</p>
<p>For a servo motor the available options are:</p>
<ul>
<li>DIN line - the control line</li>
<li>Name - The label for the device. This label appears later in other config dialogues and makes it easy for you to distinguish it from other devices</li>
</ul>
<p>In this tutorial you use pin2 for the control line and "Servo" as label.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-09.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-09.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-09.png" height="470" width="594"></p>
<p>There is one step missing: You have to upload the updated configuration to your selected board. Click on the upload-button in the toolbar. The button is the first one.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-12.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-12.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-12.png" height="470" width="594"></p>
<p>A message appears that tells you that the upload has been successful. Now your MobiFlight restarts and knows that a new device has been attached and that it is a servo motor.</p>
<p>You close the settings dialog by clicking on the "OK"-Button. You are back to the overview - which is still empty.</p>
<p>Now you are going to create a new configuration for the flaps position of your airplane in your flight simulator.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-14.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-14.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-14.png" height="348" width="591"></p>
<p>First, you assign a name in the "Description"-field. In this tutorial this is "Flaps Position".</p>
<p>Click on the "..."-button at the end of the row. The Config Wizard shows up.</p>
<p>Choose the correct FSUIPC preset, in this case we take "Flaps - Position 1" as a good starting point.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-16.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-16.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-16.png" height="487" width="596"></p>
<p>Click "OK"-button next to the Drop Down.</p>
<p>Now all settings are automagically set for you with the values from the preset. Easy, huh?</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-17.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-17.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-17.png" height="487" width="596"></p>
<p>Go to the "Compare"-Tab and deactivate the checkbox, because in this case we don't need any comparison since all values are used to control your servo. (The preset was intended to be used with a led).</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-27.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-27.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-27.png" height="487" width="596"></p>
<p></p>
<p>Now go to the "Display"-tab. </p>
<p>In the Display Type section, choose the correct MobiFlight Board from the list.</p>
<p>From the next "Use Type"-Drop-Down select "Servo".</p>
<p>The Display Settings section automatically refreshes.</p>
<p>Choose "Servo"-Item from the DropDown "Servo".</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-20.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-20.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-20.png" height="487" width="596"></p>
<p>Hit the Test-button. The servo motor now should rotate until the maximum deflection of 180 degrees.</p>
<p>If you like you can reduce the full rotation amount by adjusting the value for "Max. rotation". The less the value the less the servo rotates. This makes sense if you don't want to use the full 180 degrees or if you like to prevent that the servo turns too much and makes some strange noises. Try out your settings by clicking the test button.</p>
<p class="alert alert-info">If your motor does not respond, then please check the control line connection to your MobiFlight Board. Check also Voltage Pin and GND.</p>
<p>If the servo moves as expected, click the stop-button again.</p>
<p>Set the Min. Value to zero - this is the smallest value that the FSUIPC offset holds for the flaps.</p>
<p>Set the Max. Value to 16383 - this is the greatest value that the FSUIPC offset holds for the flaps.</p>
<p class="alert alert-info">These settings might be different for aircrafts others than the default ones - so please first try with a default plane</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-28.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-28.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/servo/tutorial-servo-step-28.png" height="487" width="596"></p>
<p>Close the ConfigWizard-Dialog by clicking the OK-Button.</p>
<p>Activate the newly added config row by clicking the checkbox in front of it.</p>
<p>Start your favourite flight simulator, e.g. FSX.</p>
<p>Load your flight.</p>
<p>Wait a moment until the FSUIPC-Connection has been established. This is indicated by FSUIPC status icon in the statusbar.</p>
<p>Let the MobiFlight Connector run by clicking the Start-button in the main toolbar.</p>
<p>Once you are in your airplane and master battery switch is turned on, start to change the flaps position.</p>
<p>Your servo should move accordingly.</p>
<h3>Congratulations!!!</h3>
<p>Within a couple of minutes and some simple steps you managed to built a flaps indicator. O yes - that was easy!</p>
<p>Please let us know how the tutorial worked for you <a href="http://www.mobiflight.de/forum.html">on the forums</a> and tell us more about the things you build with the help of MobiFlight!</p>
<p></p>
</div>

</div>