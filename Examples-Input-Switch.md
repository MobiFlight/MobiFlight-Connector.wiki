> [!CAUTION]
> This tutorial is obsolete. See the [updated documentation](https://docs.mobiflight.com/devices/button-switch/) to learn how to use switches with MobiFlight.

<div class="col-md-8 col-xs-12">
<div class="ce_text">

<h2>Let's start</h2>

<p>In this tutorial you connect a switch to your Arduino Mega board. The switch will be configured in such a way that you control the parking brake of your aircraft in the simulator. Therefore you set the correct value at an FSUIPC offset.</p>
<p>First, you'll see how to electronically connect the switch. Then the configuration of the software is explained step by step.</p>
<p>The tutorial extends the <a href="de/tutorials/led-parkbremse.html">LED Tutorial</a> - if you haven't done it yet this might be a good moment. In the schematic pictures the LED shows up.</p>
</div>

<h2 class="ce_headline" id="Connection_of_switch_using_Arduino_Mega">Connection of switch using Arduino Mega</h2>

<div class="ce_text">

<p>The connection of the switch can be done directly at one of the pins of your arduino Mega board.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-example-board.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-example-board.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-example-board.png" height="249" width="800">In this example a switch is connected to "pin 40" and "GND".</p>
</div>

<h2 class="ce_headline" id="Configuration_of_MobiFlight_Connector">Configuration of MobiFlight Connector</h2>

<div class="ce_text">

<p>After starting MobiFlight Connector you'll see the main window with an overview of your current configurations. In this example nothing is configured so far.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step01.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step01.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step01.png" height="345" width="588"></p>
</div>

<h3 class="ce_headline" id="Adding_a_switch">Adding a switch</h3>

<div class="ce_text">

<p>Open the settings dialog, so that you can configure the MobiFlight-Board correctly. It must know at which pin a certain device is connected - in this case our switch.</p>
<p>Click <strong>Extras &gt; Settings &gt; MobiFlight Modules-Tab</strong></p>
<p>Choose the desired MobiFlight Board from the tree view at the left.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-002.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-002.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-002.png" height="468" width="597"></p>
<p>In the toolbar below the tree view, different actions are available. To add a switch click "New Device" &gt; "Switch".</p>
<p>You can also right-click above the module in the tree view. A context menu comes up which offers the same option (see screenshot)</p>
<p>A switch has been added to your module.</p>
<p>On the right side you can configure device specific options.</p>
<p>For a switch there are only two things</p>
<ul>
<li>Pin - this is the pin where the switch is connected at - in this case pin 40</li>
<li>Name - you can assign a meaningful name to the switch. This name is later used for configurations and makes it easier for you. In this example we go with the default name "Button"</li>
</ul>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-003.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-003.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-003.png" height="468" width="597"></p>
<p>Changes are currently only made in the tree view. The module has not yet received the new configuration. Let's do that now.</p>
<p>Upload the current configuration to you module by clicking the upload-button on the very left of the toolbar.</p>
<p>A message appears if the upload was successful. Now your MobiFlight board knows what to do even if you reset it or power off.</p>
<p>You can now close the settings dialog by clicking OK-Button. You will be back in the main window with the configuration overview - which still is empty.</p>
</div>

<h3 class="ce_headline" id="Assign_a_function">Assign a function</h3>

<div class="ce_text">

<p>Your MobiFlight Board knows now that there is a switch connected at pin 40, but you still have to assign an action to it when its pressed or released.</p>
<p>First, you change to the inputs-tab which contains all configurations for inputs. The list currently is empty because we have not configured anything yet.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-004.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-004.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-004.png" height="345" width="588"></p>
<p>Let's create a new configuration for the parking brake switch.</p>
<p>First, assign a name to the configuration by double-clicking on the description field. Name it "parking brake".</p>
<p>Click on the "..."-Button at the end of the row. This will open the <strong>"Input Config Wizard"</strong>.</p>
<p>The Input Config Wizard is similar to the Config Wizard used for outputs. We had introduced it in the <a href="en/tutorials/led-parking-brake.html">LED tutorial</a>.</p>
<p>Change to the "Input"-Tab since we don't need any preconditions for our configuration.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-005.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-005.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-005.png" height="477" width="396"></p>
<p>Choose your connected module from the "Module"-DropDown-list.</p>
<p>Choose your configured switch from the "Device" drop down list.</p>
<p>Once you have selected your switch, the input setting section will update accordingly and offer assignment options for your switch.</p>
<p>A switch allows to assign different actions for the "On press" (you have pressed or closed it) and "On release" events (you have released or opened it). The parking brake state will be set via a FSUIPC offset.</p>
<p>Hence, at "Input Settings" &gt; "Action type" you choose "FSUIPC Offset".</p>
<p>Select the preset "General - Parking Brake" from the preset list.</p>
<p>Click "use"-Button next to the DropDown-Field to confirm.</p>
<p>Now nearly all settings are automagically set. But, the actual value that shall be set at the FSUIPC offset once you toggle the switch is still missing. The FSUIPC offset value must be "1" if the parking brake is set, "0" if it is released.</p>
<p>Therefore, put the value "1" in the field "Value".</p>
<p>Your settings should now look like the following:</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-006.png" alt="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-006.png" title="https://www.mobiflight.com/tl_files/bootstrapbase/img/tutorials/switch/switch-tutorial-step-006.png" height="477" width="396"></p>
<p>Go to the "OnRelease"-Tab and perform the same steps there.</p>
<p>This time, use 0 in the "Value" field.</p>
<p>Close the "Input Config Wizard"-Dialog by clicking the "OK"-button.</p>
<p>As a last step you have to activate your config row. Click the checkbox at the beginning of the row. Only active configuration rows are later executed.</p>
</div>

<h3 class="ce_headline" id="Test_it">Test it!</h3>

<div class="ce_text">

<p>Start your favourite flight simulator, e.g. Microsoft Flight Simulator X or x-plane.</p>
<p>Load and start your flight.</p>
<p>Wait a moment until the FSUIPC connection becomes established. You can see the status of the connection in the status bar indicated by the green symbol.</p>
<p>Let the MobiFlight Connector run, by clicking the "Start"-Button in the toolbar.</p>
<p>Now toggle your switch and set and release the parking brake with it. Your switch and the parking brake are always in sync. That's cool isn't it?</p>
<p>If you have also done the <a href="en/tutorials/led-parking-brake.html">Tutorial - The 1st LED</a> and your config is still active, then this should do well together. The LED turns on and off accordingly.</p>
<h3>Congratulations captain!</h3>
<p>You have successfully configured your first switch and you have controled the value of an FSUIPC offset. Go ahead and try out more stuff, like settings lights, fuel pump or your engine starter.</p>
<p>Tell us on the <a href="http://www.mobiflight.de/forum.html">forum about your progress</a> and your project. We are looking forward to your feedback!</p>
<p></p>
</div>

</div>