> [!CAUTION]
> This tutorial is obsolete. See the [updated documentation](https://docs.mobiflight.com/devices/stepper-motor/) to learn how to use stepper motors with MobiFlight.

<div class="col-md-8 col-xs-12">
<div class="ce_text">

<h2>Let's go</h2>

<p><b>For this tutorial you need the following components</b></p>
<ul>
<li>Newest Version of MobiFlight Connector (min. Version 7.9.0)</li>
<li>Arduino Mega 2560 with newest MobiFlight Firmware</li>
<li>x27 Stepper (Singleshaft) and/ or&nbsp; x40 (DoubleShaft) Stepper</li>
<li>Treibermodul -Easy Driver V4.4.-</li>
<li>Mains Lead, Soldering Iron, Soldering tin, Dupont-Pins e.g.</li>
</ul>
</div>

<h2 class="ce_headline" id="Connecting_the_x27">Connecting the x27 Stepper to the Arduino Mega</h2>

<div class="ce_text">

<p class="img-responsive"><img src="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-x27.png" width="556" height="423" alt="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-x27.png" title="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-x27.png"></p>
</div>

<h2 class="ce_headline" id="Configuration_in_the_MF_Connector">Configuration in the MF Connector</h2>

<div class="ce_text">

<p>After opening the Mobiflight Connector, you will see an overview of the current Configuration. In the example this is empty because nothing has been configured yet.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-config.png" width="487" height="286" alt="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-config.png" title="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-config.png" style="display: block; margin-left: auto; margin-right: auto;"></p>
<p>In the example on the next screenshot we configure the CHT via the Preset.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-config-wizard.png" width="302" height="408" alt="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-config-wizard.png" title="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-config-wizard.png" style="display: block; margin-left: auto; margin-right: auto;"></p>
<p>Here we manually set Pin 7 and Pin 6 under Modules. A double assignment is not provided in the drop down field.</p>
<p>However, no further setting may occupy these Pins. These may have to be changed or deleted.&nbsp;</p>
<p>Finally, the Config must be saved and uploaded to the Arduino Board.</p>

**UPDATE NOTE: Changes in the Mobiflight user interface do not allow the use of pins that have already been assigned.  Workaround is to edit the board configuration mfmc file directly with a text editor app.**

<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-settings-device.png" width="308" height="377" alt="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-settings-device.png" title="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-settings-device.png" style="display: block; margin-left: auto; margin-right: auto;"></p>
<p>The Stepper Motor setting is to be carried out as follows.</p>
<p>Adjustments via</p>
<ul>
<li>Compare</li>
<li>Transform</li>
<li>Presets</li>
</ul>
<p>remain still possible.</p>
<p><img class="img-responsive" src="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-config-wizard-settings.png" width="304" height="422" alt="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-config-wizard-settings.png" title="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-config-wizard-settings.png" style="display: block; margin-left: auto; margin-right: auto;"></p>
</div>

<h2 class="ce_headline" id="Connection_the_x40_Stepper_Motor_to_the_Arduino_Mega">Connection the x40 Stepper Motor to the  Arduino Mega</h2>

<div class="ce_text">

<p class="img-responsive"><img src="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-x27-pins.png" width="420" height="253" alt="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-x27-pins.png" title="https://www.mobiflight.com/tl_files/en/tutorials/community-guides/easy-driver-x27/easy-stepper-tutorial-x27-pins.png" style="display: block; margin-left: auto; margin-right: auto;"></p>
<p>- EasyDriver for Motor: 1a, 2a, 3a,4a</p>
<p>- EasyDriver for Motor: 1b, 2b, 3b, 4b</p>
</div>

<div class="ce_text">

<p>Kudos to<strong> aero-max </strong>who created this tutorial&nbsp;for MobiFlight in January 2021.</p>
</div>

</div>