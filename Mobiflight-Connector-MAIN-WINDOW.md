<div class="col-md-8">
<h2 class="ce_headline" id="Main_Window">Main Window</h2>

<div class="ce_text" id="hauptansicht">

<p><img style="display: block; margin-left: auto; margin-right: auto;" title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-main-window.png" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-main-window.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-main-window.png" height="345" width="624"></p>
</div>

<h3 class="ce_headline" id="menubar">Menubar</h3>

<div class="ce_text">

<p>The menu bar contains the following items</p>
<ul>
<li><strong>File </strong>- allows to load &amp; save configurations and additionally allows quick access to the last five configs loaded by the user.</li>
<ul>
<li><strong>New</strong>-Create a new MF config file</li>
<li><strong>Open</strong>-Open MF config file</li>
<li><strong>Merge</strong>-Merge 2 MF config file</li>
<li><strong>Save As</strong>-Save a copy of current MF config file</li>
<li><strong>Recent Documents</strong>-Open a config file from last 5 open</li>
</ul>
<li><strong>Extras</strong> - the following menu items exist<br>
<ul>
<li><strong>MSFS2020</strong> - Install MSFS2020 WASM  module and Events</li>
<li><strong>Manage Orphaned serial</strong> - Opens dialog to manage orphaned serials of arcaze modules in current config</li>
<li><strong>Settings </strong>- Mobiflight-Connector main settings</li>
</ul>
</li>
<li><strong>Help </strong>-
<ul>
<li><strong>Open help in web</strong> - brings you to the current website</li>
<li><strong>Check for update</strong> - checks on the internet if updates are available</li>
<li>Information about current software version</li>
</ul>
</li>
</ul>
<p></p>
</div>

<h3 class="ce_headline" id="Toolbar">Toolbar</h3>

<div class="ce_text">

<p><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-main-toolbar.png" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-main-toolbar.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-main-toolbar.png" height="29" width="621"></p>
<ul>
<li><strong>Save</strong> - save the current configuration. It is enabled if there are changes made to the current configuration.</li>
<li><strong>Run</strong> - executes the current configuration. It is only clickable if supported modules are recognized (MobiFlight Board or Arcaze) and your flight sim is running</li>
<li><strong>Test</strong> - executes the Test Mode. For each configuration item the test mode is toggled. With this function you can check that your configuration is addressing the correct output device. It helps most with LEDs and 7 segment displays</li>
<li><strong>Stop</strong> - Stops the currently active mode (Run/Test).</li>
<li><strong>AutoRun</strong> - Can be activated and then runs MF Connector automatically on next start using the last loaded Configuration (Run-Mode). The application minimizes to the taskbar and it waits until the connection to your flight sim becomes available.<br> <br>The order of start (MFConnector and flight sim) does not matter. This makes it easy to be started by FSUIPC on automatically during start up of your flight sim.</li>
<li><strong>Exit </strong>- Closes the application.<br> <strong>Hint</strong>: If there are still unsaved changes, you will see a message that informs you and gives you the possibility to first save your changes or discard them - as you like.</li>
</ul>
<p></p>
</div>

<h3 class="ce_headline" id="configurationslist-outputs">Configuration list - Outputs</h3>

<div class="ce_text">

<div id="section_2"><span id="Hauptansicht"></span>
<div id="section_5"><span id="Konfigurationsliste"></span>
<p style="text-align: center;"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-configuration-list-outputs.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-configuration-list-outputs.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-configuration-list-outputs.png" height="232" width="621"></p>
<p>The configuration list on the output tab shows you all entries of the currently loaded file (see file name in title bar).</p>
<p>The config list items contain the following information:</p>
<ul>
<li><strong>Active</strong> - the config item is activated. Only active items are updated with FSUIPC values when running the software. Also during Test Mode only the active items are considered.<br> &nbsp;</li>
<li><strong>Description</strong> - You can assign a meaningful name for each config item. Double click on the field in the desired row to activate edit mode.<br> &nbsp;</li>
<li><strong>FSUIPC Offset</strong> - It shows the used FSUIPC offset. It helps for orientation and can be helpful for sorting the rows.<br> &nbsp;</li>
<li><strong>Module Serial </strong>- The serial number or the name of the used module. It helps for orientation and can be helpful for sorting the rows when using various modules.<br> &nbsp;</li>
<li><strong>FSUIPC Value </strong>- Current FSUIPC value which has been read by the software. Only up-to-date if the software is connected to the flight sim and running (Run Mode).<br> &nbsp;</li>
<li><strong>Output Value</strong> - Current value which is used for the output device. This value can vary from the original FSUIPC value according to the rules you configure in the Config Wizard.<br> &nbsp;</li>
<li><strong>... </strong>- Click on the button to access the Config-Wizard (see. 2.). You can also open the Config-Wizard by double clicking on the row.</li>
</ul>
</div>
</div>
</div>

<h3 class="ce_headline" id="configurationslist-inputs">Configuration list - Inputs</h3>

<div class="ce_text">

<div id="section_2"><span id="Hauptansicht"></span>
<div id="section_5"><span id="Konfigurationsliste"></span>
<p style="text-align: center;"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-configuration-list-inputs.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-configuration-list-inputs.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-configuration-list-inputs.png" height="230" width="624"></p>
<p>The configuration list on the inputs tab shows you all entries of the currently loaded file (see file name in title bar) concerning input configuration.</p>
<p>The config list items contain the following information:</p>
<ul>
<li><strong>Active</strong> - the config item is activated. Only active items are considered and evaluated when running the software.<br> &nbsp;</li>
<li><strong>Description</strong> - You can assign a meaningful name for each config item. Double click on the field in the desired row to activate edit mode.<br> &nbsp;</li>
<li><strong>Input</strong> - It shows the name of the used input device and the module's name. It helps for orientation and can be helpful for sorting the rows.<br> &nbsp;</li>
<li><strong>Type </strong>- The type of input device. It helps for orientation and can be helpful for sorting the rows.<br> &nbsp;</li>
<li><strong>... </strong>- Click on the button to access the Input-Config-Wizard (see. 3.). You can also open the Input-Config-Wizard by double clicking on the row.</li>
</ul>
</div>
</div>
</div>

<h3 class="ce_headline" id="Statusbar">Statusbar</h3>

<div class="ce_text">

<div id="section_2"><span id="Hauptansicht"></span>
<div id="section_6"><span id="Status-Leiste"></span>
<p style="text-align: center;"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-main-statusbar.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-main-statusbar.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-main-statusbar.png" height="30" width="608"></p>
<ul>
<li><strong>Modules -</strong> shows the status of currently connected modules.
<ul>
<li>gelb - No supported module has been found<br> &nbsp;</li>
<li>grün - at least one supported module has been recognized on your PC<br> &nbsp;</li>
</ul>
</li>
<li><strong>FSUIPC Status </strong>- indicates the status of your FSUIPC or say flight sim connection.
<ul>
<li>gelb - FSUIPC has not been detected as available - Possible reason: Your flightsimulator has not been started yet, is still loading or FSUIPC is not installed on your computer.<br> &nbsp;</li>
<li>grün - Software is connected with your Flight Sim through FSUIPC<br> &nbsp;</li>
</ul>
</li>
<li><strong>Status Info...</strong> - Indicates status of your execution mode<br>
<ul>
<li>"Status Info..." - The software is currently not in Run Mode. You stopped it or an have not yet started it. While not running, the FSUIPC values will and attached devices will not be updated.<br> &nbsp;</li>
<li>"Running..." - Currently MobiFlight Connector is in "Run-Mode". Values are read from and written to FSUIPC, output and input devices are also updated.<br> <br> Hint:&nbsp; As long as the little dots move around, the application is running fine. Should they stop to move it is likely that an error occured and the "Run mode" stopped or the application has to be restarted (latter case happens only very rarely).</li>
</ul>
</li>
</ul>
</div>
</div>
</div>

<h2 class="ce_headline" id="Settings-Dialog">Settings dialog</h2>

<div class="ce_text">

<div id="section_7"><span id="Settings-Dialog"></span>
<p>The settings dialog provides access to general and module specific configuration options.</p>
<p>You can access the settings dialogue via the main menu "Extras" &gt; "Settings".</p>
</div>
</div>

<h3 class="ce_headline" id="General-Tab">General Tab</h3>

<div class="ce_text">

<div id="section_7"><span id="Settings-Dialog"></span><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-general.png" style="display: block; margin-left: auto; margin-right: auto;" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-general.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-general.png" height="462" width="408"><a title="wizard_tab_fsuipc.png" href="http://wiki.simple-solutions.de/@api/deki/files/276/=wizard_tab_fsuipc.png" rel="internal"></a>
<div id="section_8">
<p>The following options can be configured on the general settings tab:</p>
<ul>
<li><strong>Recent files</strong> - Set the number of files which are shown in the recent files list. 5 is default.</li>
<li><strong>Test mode speed</strong> - If you have a larger number of output config items then it makes sense to change this to a faster value. Default is slow (1 second per row).</li>
<li><strong>Logging</strong> - if you experience problems with the software it might be helpful to enable the logging mode and set the Log level to info or debug. You can later provide the information on the forum so that the cause of the problem can be found more easily. <br><strong>Normally you do not need to active logging - it slows down the performance a little and might cause problems e.g. with encoder readings.</strong></li>
</ul>
</div>
</div>
</div>

<h3 class="ce_headline" id="ArcazeModules-Tab">Arcaze Modules - Tab</h3>

<div class="ce_text">

<div id="section_7"><span id="Settings-Dialog"></span>
<div style="display: block; margin-left: auto; margin-right: auto;" class="internal default" src="http://wiki.simple-solutions.de/@api/deki/files/290/=settings-general.png" alt="settings-general.png" id="section_9">
<p style="text-align: center;"><a title="wizard_tab_fsuipc.png" href="http://wiki.simple-solutions.de/@api/deki/files/276/=wizard_tab_fsuipc.png" rel="internal"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze.png" height="462" width="408"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze-display-driver.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze-display-driver.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze-display-driver.png" height="462" width="408"></a></p>
<p style="text-align: center;"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze-led-driver-2.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze-led-driver-2.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze-led-driver-2.png" height="462" width="408"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze-led-driver-3.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze-led-driver-3.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-arcaze-led-driver-3.png" height="462" width="408"></p>
<p>On the "Arcaze Modules"-Tab you can configure extension modules that you use on your aracze modules, like LED Driver v2 / v3 / v32 or Display Driver. If none is connected the Extension Type is called "<em>InternalIO</em>"</p>
<ul>
<li><strong>Available Arcaze Modules</strong>, a list with currently connected Arcaze modules, that you can configure.</li>
<li><strong>Module Settings</strong> - In this section you provide the information about the extension modules. This is needed so that the extension modules are initialized correctly and everything works as expected.<br><br>Click on the desired arcaze module in the list on the left and then choose from the following options:<br>
<ul>
<li><strong>Type</strong> - InternalIO, DisplayDriver, LedDriver2 oder LedDriver3</li>
<li><strong>Count</strong> - the number of connected modules at the Arcaze-Board</li>
<li><strong>Global Intensity</strong> - The globale intensity of the LEDs, only available for Display Driver and LED Driver 3/32</li>
</ul>
</li>
</ul>
</div>
</div>
</div>

<h3 class="ce_headline" id="MobiFlightModules-Tab">MobiFlight Modules - Tab</h3>

<div class="ce_text">

<p><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-mobiflight.png" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-mobiflight.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-mobiflight.png" height="462" width="408"></p>
<p>On the "MobiFlight Modules"-Tab you can configure your mobiflight boards. You can:</p>
<ul>
<li>Flash a stock arduino board so that it turns into a MobiFlight board<br>See the <a href="en/documentation/firmware.html">firmware update documentation for details</a></li>
<li>You can configure your MobiFlight board by adding or removing devices<br>See the <a href="en/tutorials.html">tutorials section for the different device types</a></li>
</ul>
</div>

<h3 class="ce_headline" id="FSUIPC-Tab">FSUIPC-Tab</h3>

<div class="ce_text">

<div id="section_7"><span id="Settings-Dialog"></span>
<div id="section_10"><span id="FSUIPC-Tab"></span>
<p style="text-align: center;"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-fsuipc.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-fsuipc.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-settings-dialog-fsuipc.png" height="462" width="408"></p>
<p>It is possible to adjust the pollin interval - this means the frequency with which the data is updated from and to FSUIPC. The value can be set in the range of 100ms to 500ms. The lower the value the more often data is updated. For servo motors it makes sense to have a lower value so that it runs smoother.</p>
<p>Until now I have not detected any noticable negative impact on the performance of the flight sim.</p>
</div>
</div>
</div>

<h2 class="ce_headline" id="Config-Wizard">Config-Wizard</h2>

<div class="ce_text">

<div id="section_11"><span id="Config-Wizard"></span>
<div>The Config-Wizard let's you to edit your configuration items in a user friendly and convenient way by distributing different aspects of the configuration over different tabs.</div>
<p>You can open the Config Wizard with the following actions:</p>
<ul>
<li>Click on "..."-Button in "Outputs"-configuration list</li>
<li>Double click on a configuration item (row) on any cell other than "Description"</li>
<li>Use space bar when the focus is set on "..."-Button - e.g. after using the tab-key.</li>
</ul>
</div>
<p></p>
</div>

<h3 class="ce_headline" id="config-wizard-FSUIPC-Tab">FSUIPC-Tab</h3>

<div class="ce_text">

<div id="section_11"><span id="Config-Wizard"></span>
<div id="section_12">
<p style="text-align: center;"><a title="wizard_tab_fsuipc.png" href="http://wiki.simple-solutions.de/@api/deki/files/276/=wizard_tab_fsuipc.png" rel="internal"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-FSUIPC.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-FSUIPC.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-FSUIPC.png" height="477" width="350"></a></p>
<p>You provide all FSUIPC relevant information on the FSUIPC-Tab:</p>
<ul>
<li><strong>Load preset - Use preset</strong> - You can use predefined Settings that come with the MobiFlight Connector. It is the easiest way to use FSUIPC Offsets. <br>You load a preset by:
<ul>
<li><strong>Selecting the desired function </strong>from the drop down list, you can type the beginning of an item to reduce the number of items in the list</li>
<li><strong>Confirm the selection</strong> by clicking on the "use"-Button - you will see that all values are set automatically. Have a look at the Tutorials Section for a more practical example.<br><br></li>
</ul>
</li>
</ul>
<p style="text-align: center;"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-FSUIPC-preset.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-FSUIPC-preset.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-FSUIPC-preset.png" height="477" width="350"></p>
<ul>
<li><strong>Base settings</strong> - FSUIPC Basis-Einstellungen <br>Offset, Value Typeand Byte Size of an Offset are all provided in the FSUIPC documentation that come with your FSUIPC installation.<br> &nbsp;</li>
<li><strong>More Options</strong> - Additional settings that are required for some FSUIPC offsets<br>
<ul>
<li><strong>Mask value with </strong>- The default value that is set, when you change the byte size normally is the correct one. The value allows you to explicitly mask certain bits of a value.<br> <br><strong>Example:</strong> "Lights"-Offset 0x0D0C - hier the various bits represent the states of different lights of an aircraft.<br>An example are the "Landing Lights" which are contained as preset.<br><br></li>
<li><strong>BCD mode</strong> - Activates BCD Mode und interprets the value at the offset a little bit different. If you have to enable BCD-Mode or not is mentioned in the FSUIPC-Offset-Documentation. <br>An example for BCD encoded values are Offsets regarding NAV-, COM- und SQUAWK-readings.<br> &nbsp;</li>
<li><strong>Multiply by</strong> - You can multiply the FSUIPC value by the given value. The FSUIPC documentation indicates if you need this kind of transformation or not. <br><strong>Example:</strong>&nbsp; Autopilot Heading - divide value at offset (65536/360)<br> <br><em>You can also apply more complex mathematical formulas on the comparison tab.</em></li>
</ul>
</li>
</ul>
<p><strong>Hint</strong>:</p>
<p>All information that is needed to properly configure a FSUIPC offset can be retrieved from the FSUIPC-SDK-Documentation:</p>
<ul>
<li>FSUIPC4 Offsets Status.pdf</li>
<li>FSUIPC for Programmers.pdf</li>
</ul>
<p>Both PDFs are available in the freely available FSUIPC SDK and also normally ship with you FSUIPC installation files, see Peter Dowson's FSUIPC Website <a class=" external" title="http://www.schiratti.com/dowson.html" href="http://www.schiratti.com/dowson.html" rel="external nofollow" target="_blank">http://www.schiratti.com/dowson.html</a> for up-to-date links.</p>
</div>
</div>
</div>

<h3 class="ce_headline" id="Comparison-Tab">Comparison-Tab</h3>

<div class="ce_text">

<div id="section_11"><span id="Config-Wizard"></span>
<div id="section_13"><span id="Comparison-Tab"></span>
<p style="text-align: center;"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-compare.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-compare.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-compare.png" height="477" width="350"></p>
<p>The Comparison-Tab allows to define simple Comparison rules. By this you can change the value before using it for output. This is quite useful for a broad number of FSUIPC offset values.</p>
<p><strong>Example:</strong> The indication of the Flaps Position - the output that drives the LED shall be 1 of the FSUIPC value is exactly 4096. In any other case it shall be 0 (off).</p>
<p><strong>Hint: </strong>You can only define one comparison rule. It is not possible to define e.g. a lower and upper limit at the same time. <strong></strong>You must use the powerful feature of "Preconditions" for this. With Preconditions you can combine an unlimited number of such conditions.</p>
<h3>Tips &amp; Tricks for comparisons</h3>
<p>The following possibilites are availabe for the fields "set it to" and "else set it to":</p>
<ul>
<li>You can leave the field empty to use the currently provided value.</li>
<li>You can also use "$" to reference the currently provided number.</li>
<li>If you want to blank a 7-segment display module, you can use "SPACES"</li>
<li>You can use characters as values for 7-segment displays, e.g. dashes "---"</li>
<li>You can have complex calculations by using the supported <a href="en/documentation/software.html#Expression-Engine"><strong>expression engine syntax</strong></a></li>
</ul>
</div>
</div>
</div>

<h3 class="ce_headline" id="Display-Tab">Display-Tab</h3>

<div class="ce_text">

<div id="section_11"><span id="Config-Wizard"></span>
<div id="section_15"><span id="Display-Tab"></span>
<p style="text-align: center;"><a title="wizard_tab_display_pin.png" href="http://wiki.simple-solutions.de/@api/deki/files/275/=wizard_tab_display_pin.png" rel="internal"><img title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-display-pin.png" class="internal default" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-display-pin.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-display-pin.png" height="477" width="350"></a></p>
<p>The Display-Tab allows you to define how the current value is displayed. You specify whether a LED is used or a LED 7 Segment Module or any other supported ouput type. Every output device / type has it's own additional settings.</p>
<p>In the lower part of the tab page you can use the test mode function to verify that your display configuration makes sense. It triggers the same test function as if you run the Test Mode from the Main Window.</p>
<ul>
<li><strong>Display Type</strong> - Definiert Modul und Display-Typ. Aktuell sind folgende Typen auswählbar:
<ul>
<li><strong>Pin </strong>- Use an output device of your MobiFlight Board or an arbitrary pin on your Arcaze module.<br><br></li>
<li><strong>Display Module </strong>- Use a 7-segment module configured on your MobiFlight board or one of the Arcaze LED Display Extension boards connected to your Arcaze board.<br>&nbsp;</li>
<li><strong>Stepper -&nbsp;</strong>Use a stepper motor which is connected and configured on your MobiFlight Board.<br>&nbsp;</li>
<li><strong>Servo</strong> -&nbsp;Use a servo motor which is connected and configured on your MobiFlight Board.<br>&nbsp;</li>
<li><strong>BCD4056 </strong>- Erlaubt die Ansteuerung einer 7-Segment-Anzeige unter Verwendung des CMOS-Bausteins (not really tested)<br> &nbsp;</li>
</ul>
</li>
<li><strong>Display Settings</strong> - Depending on the display type different options can be set<br>
<ul>
<li><strong>Pin </strong>- Configure desired Output device (MobiFlight) or Port and Pin (Arcaze) via the dropdowns.<br><br><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-display-pin.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-display-pin.png" title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-display-pin.png" height="477" width="350"><br><br><strong>For Arcaze Users:</strong><br>If you have configured an LED Driver v3/v32 on your selected Arcaze Board you can also define an indvidual brightness value for ports others than A + B.<br> <br>
<p style="text-align: center;"><a title="wizard_tab_display_leddigits.png" href="http://wiki.simple-solutions.de/@api/deki/files/274/=wizard_tab_display_leddigits.png" rel="internal"><img class="internal default" src="http://wiki.simple-solutions.de/@api/deki/files/302/=config-wizard-display-ledv3.png" alt="config-wizard-display-ledv3.png"></a></p>
</li>
</ul>
<ul>
<li><strong><strong>Display Module</strong>&nbsp;</strong>- For 7-segment-modules you sepcify the following settings:<br><br><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-display-display-module.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-display-display-module.png" title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-display-display-module.png" height="477" width="350">
<ul style="margin-left: 40px;">
<li><strong>Addr</strong> - Select the desired Led-Module-Device (MobiFlight) or the appropriate address (Arcaze)<br> &nbsp;</li>
<li><strong>Connector </strong>- Select a number other than 1 if you have chained your LED Modules (MobiFlight), select the number of the connector on your Arcaze module (Arcaze only)<br> &nbsp;</li>
<li><strong>Number of digits </strong>-&nbsp; The number of digits of your LED module.<br><br>MobiFlight: Normally you can simply leave it with default "8"<br><br>For Aracze users: This is important so that it works correctly when you use two LED modules on the same Display Driver.<br> &nbsp;</li>
<li><strong>Use Left Padding</strong> - A padding is applied to the left. You can choose between "Zeros" or "Spaces". This is helpful for values like Heading "010" or V/S "&nbsp; 200".<br> &nbsp;</li>
<li><strong>Use Display</strong> - Every checkbox represents on digit where the values are displayed.<br> </li>
<li><strong>Set decimal point</strong> - You define where a decimal point shall be put.</li>
</ul>
</li>
</ul>
</li>
</ul>
<ul style="margin-left: 40px;">
<li>
<p><strong>BCD4056 </strong>- This type is NOT really SUPPORTED:</p>
<ul>
<li><strong>Strobe </strong>- The pins which is connected to the Strobe-Pin of your BCD4056 CMOS<br> &nbsp;</li>
<li><strong>Pins </strong>- The pins / outputs of the four input pins on your BCD4056 CMOS.</li>
</ul>
</li>
</ul>
<p style="text-align: center;"><img class="internal default" src="http://wiki.simple-solutions.de/@api/deki/files/301/=config-wizard-display-bcd.png" alt="config-wizard-display-bcd.png"></p>
</div>
</div>
</div>

<h3 class="ce_headline" id="Precondition-Tab">Precondition-Tab</h3>

<div class="ce_text">

<div id="section_11"><span id="Config-Wizard"></span>
<div id="section_16">You can define preconditions which have to be fulfilled so that your configuration is evaluated further. With this, more possibilities come up, like z.B. Multi-Radio-Instrumente, that depending on a switch' position show different readings. This allows to display e.g COM1, COM2, NAV1, NAV2 oder ADF on a common display.
<p>You can define an unlimited number of precondition items and combine them logically with "AND" or "OR".</p>
<p style="text-align: center;"><img src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-precondition.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-precondition.png" title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-precondition.png" height="477" width="350"></p>
<div id="section_17"><span id="Precondition_list_-_Vorbedingungen_bearbeiten"></span>
<h4 style="text-align: left;" class="editable"><span><strong>Precondition list</strong></span></h4>
<div class="editIcon"><span class="icon">In the upper part of the tab panel you see a list of currently defined preconditions. By right clicking on the list you access the context menu. There you have access to</span></div>
<ul>
<li><strong>Add precondition</strong><br> &nbsp;</li>
<li><strong>Remove precondition</strong><br> &nbsp;</li>
<li>Select the <strong>logic Operator, </strong>which can be<strong> </strong>"AND" or "OR" - however there is no further grouping possible, the preconditions are evaluated sequentially.</li>
</ul>
<p>You can also adtivate and deactivate a precondition. Active preconditions are marked with a "tick"</p>
</div>
<div id="section_18"><span id="Vorbedingungen_konfigurieren"></span>
<h4><span>Configure Preconditions</span></h4>
<p><span>When you select a precondition from the list, you can specify the details of the precondition.</span></p>
<p><strong>Use type of</strong> - Defines the type of precondition</p>
<ul>
<li><strong>Pin (only for Arcaze) </strong>- the state of a pin, e.g. switch.
<ul>
<li><strong>Module </strong>- The Arcaze-Modul which shall be used<br> &nbsp;</li>
<li><strong>Pin </strong>- The Pin which is used for evaluation<br> &nbsp;</li>
<li><strong>If current state is</strong> - the value for a successful comparison: On or Off</li>
</ul>
</li>
</ul>
<ul>
<li><strong>Config </strong>- You can use the value of another config entry. You can hereby use FSUIPC values from your Flight Simulator as precondition.
<ul>
<li><strong>Choose config</strong> - You select the desired config entry from the drop down list<br> &nbsp;</li>
<li><strong>If current value is</strong>&nbsp; - You select the comparison operator and can define a value.<br> <br> <strong>Hint:</strong><br>The comparison is always performed with the transformed value, the one that you see in the Output Value Column. Hence it is not using the raw value from the FSUIPC Offset.<br> <br>It is also possible to use the epxession engine syntax here, where the current value is represented by "$".</li>
</ul>
</li>
</ul>
<p>Changes must be always confirmed by hitting "Apply", otherwise they won't be saved.</p>
</div>
</div>
</div>
</div>

<h2 class="ce_headline" id="Input-Config-Wizard">Input-Config-Wizard</h2>

<div class="ce_text">

<p>The Input-Config-Wizard let's you to edit your configuration items for your input devices in a user friendly and convenient way by distributing different aspects of the configuration over different tabs.</p>
<p class="alert alert-info">This dialogue only is available for MobiFlight Devices. Arcaze users define the input functions with the Arcaze Config Tool.</p>
<p>You can open the Input Config Wizard with the following actions:</p>
<ul>
<li>Click on "..."-Button in "Inputs"-configuration list on the Inputs-Tab</li>
<li>Double click on a configuration item (row) on any cell other than "Description"</li>
<li>Use space bar when the focus is set on "..."-Button - e.g. after using the tab-key.</li>
</ul>
</div>

<h3 class="ce_headline" id="InputConfigWizard-Precondition-Tab">Precondition-Tab</h3>

<div class="ce_text">

<div id="section_11"><span id="Config-Wizard"></span>
<div id="section_16">You can define preconditions which have to be fulfilled so that your configuration is evaluated further. With this, more possibilities come up, like z.B. Multi-Radio-Instrumente, that depending on a switch' position let's you control different instruments with the same rotary switch or encoder. This allows to control e.g COM1, COM2, NAV1, NAV2 oder ADF with a common input device. In combination with the preconditions for outputs you have nice possiblities.<br>
<p>The precondition panel offers the same option as the panel of the Config Wizard for Outputs.<br><a href="en/documentation/software.html#Precondition-Tab">See this section for further details</a>.</p>
</div>
</div>
</div>

<h3 class="ce_headline" id="InputConfigWizard-Input-Tab">Input-Tab</h3>

<div class="ce_text">

<p>On the Input-Tab you configure the actions that shall happen when using a defined input device.</p>
<p><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-input-config-wizard-input.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-input-config-wizard-input.png" title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-input-config-wizard-input.png" height="477" width="396"></p>
<h3>Choose Input</h3>
<p>First you select the desired device by choosing the MobiFlight Board (module) and the configured input <strong>device</strong> from the respective drop down box.</p>
<h3>Input Settings</h3>
<p>Depending on the type you will see different Input settings options.</p>
<h4>Type Button</h4>
<p>A button offers two options or say events.</p>
<ul>
<li>On Press - Is evaluated the moment the button is pressed</li>
<li>On Release - Is evaluated the moment the button is released</li>
</ul>
<p>You don't have to assign for both events individual actions but you can.</p>
<h4>Type Encoder</h4>
<p>An encoder offers four options or say events.</p>
<ul>
<li>On Left - Is evaluated whenever the encoder is turned left, but slowly</li>
<li>On Left (Fast)- Is evaluated whenever the encoder is turned left, but quicker</li>
<li>On Right - Is evaluated whenever the encoder is turned right, but slowly</li>
<li>On Right (Fast)- Is evaluated whenever the encoder is turned right, but quicker</li>
</ul>
<p>You don't have to assign for every event individual actions but you can.</p>
<h3>Action Types</h3>
<p>Once you have selected your input device you can specify a action type for one of it's events (see above for the different device types and there events).</p>
<p>The following action types exist currently:</p>
<h4>FSUIPC Offset</h4>
<p>You can set a value of an FSUIPC offset. The options are very similiar to the ones that <a href="en/documentation/software.html#config-wizard-FSUIPC-Tab">are described in the section of the FSUIPC settings for the (Output) Config Wizard</a>.</p>
<p>The only difference is, that you have the "value"-field where you specify the actual value that shall be written to the FSUIPC offset.</p>
<p>You can reference the current value of the offset "$" and can use <a href="en/documentation/software.html#Expression-Engine">the expression engine syntax for complex calculations</a>.</p>
<p>Have a look at the example configuration for default planes that ships with MobiFlight Connector to see how to configure different offsets like for COM and NAV avionics.</p>
<h4>Key</h4>
<p><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-input-config-wizard-action-type-key.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-input-config-wizard-action-type-key.png" title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-input-config-wizard-action-type-key.png" height="477" width="396"></p>
<p></p>
<p></p>
<p></p>
</div>

<h2 class="ce_headline" id="Expression-Engine">Expression-Engine (complex formulas)</h2>

<div class="ce_text">

<div id="section_19"><span id="Expression-Engine_(Komplexe_Formeln)"></span>
<p>With the expression engine syntax you are able to perform more complex calculations in an easy way. Additionally to the original "multiply"-field on the FSUIPC-tab in the Config Wizards you have more freedom for setting and calculating values.</p>
<p>If you have a look at the FSUIPC documentation, there are a bunch of offset values that need to be transformed prior to displaying them, for example on a 7 segment LED Display. One example for such a value is the "Current Heading". If the value is smaller than 0, you have to add 360 degrees. This cannot be achieved with the "multiply".</p>
<p>Formulas that make use of the Expression Engine syntax can be put into the "If-Set-It-To-Else-Set-It-To"-fields on the "Comparison"-Tab.</p>
<p>The current value after the multiply operation can be referenced by using the "$"-symbol. It can appear various times in a formula if needed.</p>
</div>
</div>

<h3 class="ce_headline" id="Example-Current-Heading">Example "Current Heading"</h3>

<div class="ce_text">

<p><img style="display: block; margin-left: auto; margin-right: auto;" title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-expression-example-current-heading.png" class="img-responsive" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-expression-example-current-heading.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-expression-example-current-heading.png" height="477" width="350"></p>
</div>

<h3 class="ce_headline" id="Example-Leading-One">Example "Leading 1 for COM/NAV"</h3>

<div class="ce_text">

<p>When you read out the Offset value for the, e.g. COM1 you will see that it does not contain the leading "1". So instead of 126.50 you will get 2650 only. Let's simply add 10000 in any case so that we don't have to care about this when displaying the value on a MAX7219 LED Display.</p>
<p>The comparison tab would then look like this:</p>
<p><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-expression-example-com1.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-expression-example-com1.png" title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-expression-example-com1.png" class="img-responsive" height="477" width="350"></p>
<p>To the original value in all cases 10000 is added converting 2650 into 12650. For the Display you then add the decimal point and everything works like one expects it.</p>
</div>

<h3 class="ce_headline" id="advanced-formulas">Advanced formulas</h3>

<div class="ce_text">

<p>The expression engine syntax supports more complex stuff. You can use parenthesis as you know it from your math classes ;)and also there are mathematical functions available (Sin, Cos) and logical functions like known from Excel.</p>
<p>The logical functions are used for input in the example configuration, e.g. for the COM1</p>
<p><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-expression-input-com1-left.png" alt="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-expression-input-com1-left.png" title="https://www.mobiflight.com/tl_files/en/documentation/software/mfconnector-config-wizard-expression-input-com1-left.png" class="img-responsive" height="477" width="396"></p>
<p>In the "value"-field the following "if"-expression</p>
<pre>if($&gt;1900,$-100,$+1800)</pre>
<p>is used. We want to reduce the MHz-part of COM1 reading every time the "On Left" event is triggered. The solution is more or less straight forward and easy to read if you are familiar with Excel. <br>As long as the current value is greater than 1900 (119.00) we can reduce it by 100 ($-100). If the value of the COM1 reading already is smaller than 1900, e.g. (1850) 118.50, we want to make sure that it "wraps around" going up to 3650 (136.50). Therefore 1800 is added.</p>
<p>A complete documentation can be found on the <a class="external" title="nCalc Documentation" href="https://github.com/ncalc/ncalc/wiki" rel="external nofollow" target="_blank">Website of the expression engine library</a>.</p>
<p class="alert alert-info"><strong>Hint:</strong><br>Currently no real validation of your formula is performed. If the formula has a problem then an error message will be shown when the configuration is executed.</p>
</div>

</div>