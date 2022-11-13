<div class="col-md-8 col-xs-12">
<div class="ce_text">

<h2>X-Plane Setup</h2>

***

### Note: The latest beta version of MobiFlight has native support for X-Plane data refs and commands right in MobiFlight connector. 

**XPUIPC still works, since it uses the FSUIPC API that is still used by Prepar3D and FSX for example, so the instructions on this wiki page still work, however, the native dataref/command support is likely much easier to set up and use.** 

***

<p>MobiFlight was developed to work best with the very popular FSX and later Prepar3D. For both sims there is FSUIPC and this allows us to interface with these simulators and access values of displays or provide input for switches and buttons in the virtual cockpit.</p>
<p>X-Plane is a different but very exciting platform that has evolved over the last couple of years and really has become a great alternative. Especially since X-Plane 11 and the overhauled User Interface, the great graphics and more and more free as well as professional addons, the sim has never been more popular.</p>
<p>Fortunately, for X-Plane there is a plugin available that mimics FSUIPC. This is really great because this allows us to use MobiFlight not only for FSX and Prepar3D but also X-Plane.</p>
<p>The following tutorial will help you to get started quickly and understand what it takes to make MobiFlight work with X-Plane.</p>
</div>

<h2 class="ce_headline" id="install_the_xpuipc_plugin">Install the XPUIPC Plugin</h2>

<div class="ce_text">

<p>First of all you have to download and install the FSUIPC version for X-Plane called XPUIPC.</p>
<h3>Download XPUIPC</h3>
<p>You can download XPUIPC on the official FSUIPC page, which is new and really convenient.</p>
<p><a href="http://www.schiratti.com/xpuipc.html">http://www.schiratti.com/xpuipc.html</a></p>
<p>Please remember that XPUIPC was not developed by Pete Dowson who is the creator of FSUIPC. I don't believe that Pete offers support through his forum. Still it is good to know that he provides a download :-D</p>
<h3>Install XPUIPC</h3>
<p>After downloading XPUIPC, extract the contents of the zip file in a temporary folder and then copy the "XPUIPC" folder into the plugins folder of X-Plane under [X-Plane-Directory]\resources\plugins.</p>
<p>Restart X-Plane in case it is running and you will have a new menu item "XPUIPC" in your plugins menu.</p>
</div>

<h2 class="ce_headline" id="Use_XPUIPC_with_MobiFlight">Use XPUIPC with MobiFlight</h2>

<div class="ce_text">

<p>If you made it so far: Congratulations! You mastered the hard part.</p>
<p>You can now use a lot of the common FSUIPC Offsets to control your flight sim or extract data that you can visualize in your cockpit. The author of XPUIPC has already built-in support for the most frequently used offsets, like COM1, NAV1, Lights etc. All these things will work using the presets that ship with MobiFlight or if you take the offset information that comes with FSUIPC.</p>
<p>Try some of the <a href="en/tutorials.html">MobiFlight Tutorials</a> that work with FSUIPC Offsets and you will see that it will work quite well.</p>
<p>If you get to the point that a FSUIPC Offset doesn't work out of the box you will have to add your own custom configuration. The next sections will tell you how to do that.</p>
<p></p>
</div>

<h2 class="ce_headline" id="Custom_XPUIPC_Configurations">Custom XPUIPC Configurations</h2>

<div class="ce_text">

<p>Now you might get to the point where you will have either a FSUIPC Offset that is not supported by XPUIPC or you want to control or access something in X-Plane where you cannot find a FSUIPC offset for.&nbsp;</p>
<p>Fortunately, the author of XPUIPC has done a great job and provides us with a possibility to extend the built-in Offsets and Values with your custom ones. Actually it seems to me that any DataRef or any Command that is provided by X-Plane default aircraft or 3rd party addons can be mapped to a FSUIPC Offset and controlled by MobiFlight. THAT IS AWESOME!!!</p>
<h3>XPUIPCOffsets.cfg - Your tool for customization.</h3>
<p>Custom Offsets can be configured in a special config file that is part of the plugin. The file is called <strong>XPUIPCOffsets.cfg</strong> and resides inside of the XPUIPC Plugin folder: <strong>[X-Plane Directory]\resources\plugins\XPUIPC</strong>.</p>
<p>When I first had a look at it I assumed that the entire set of supported Offsets is configured in there, but this is not the case. In fact a lot of Offsets have to be built-in and the config file only illustrates how they could be defined using the syntax that is available. Why I think that? Because a lot of Offsets just work without being defined in the file.</p>
<h3>Add your own entry</h3>
<p>If you would like to create your custom configuration you just have to edit the config file and you will have to follow the syntax that XPUIPC supports. The config file itself explains the different options. It might be a little overwhelming in the beginning but take the time and read it a couple of times and you will understand how it works.</p>
<h4>Basic Syntax with Examples</h4>
<p>There is a nice tutorial that slammer88 has provided on the forums:&nbsp;<a href="https://www.mobiflight.com/forum/topic/2926.html">https://www.mobiflight.com/forum/topic/2926.html</a>&nbsp;</p>
<p>It explains how the syntax of how to read and write a DataRef and also how to trigger a command.</p>
<p>Thanks to slammer88 for providing the examples!</p>
<h4>Example: Zibo Mod 737-800</h4>
<p>There is another config shared for the popular Zibo 737-800 Mod:</p>
<p><a href="https://www.mobiflight.com/forum/topic/5648.html">https://www.mobiflight.com/forum/topic/5648.html</a></p>
<p>Thanks to Banzay for sharing this with us!</p>
</div>

</div>