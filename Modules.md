<div class="ce_text col-md-10">

<h2>Supported modules</h2>
<p>The following arduino modules are currently supported:</p>
<ul>
<li><a target="_blank" href="http://arduino.cc/de/Main/ArduinoBoardMega2560">Arduino Mega 2560 R3</a> or compatible board</li>
<li><a target="_blank" href="https://www.amazon.com/SongHe-ATMEGA2560-16AU-Pinheaders-Compatible-Mega2560/dp/B07TGF9VMQ/ref=sr_1_2?dchild=1&amp;keywords=mega+pro+mini&amp;qid=1608487815&amp;sr=8-2">Arduino Mega Pro Mini</a>&nbsp;or compatible board</li>
<li><a target="_blank" href="https://www.sparkfun.com/products/12640">Sparkfun Pro Micro</a> or compatible board</li>
<li><a target="_blank" href="https://store-usa.arduino.cc/products/arduino-uno-rev3">Arduino Uno</a> or compatible board</li>
</ul>
<p class="alert alert-info">Most clones work flawlessly. If your module is not detected by MobiFlight, it might have a new Vendor ID (VID) and Product ID (PID) which is not recognized, yet. Please report this in the forum.</p>
<h2>Experimental modules</h2>
</ul>
<ul>
<li><a href="https://www.arduino.cc/en/Guide/ArduinoMini">Arduino Mini</a>&nbsp;- not available anymore</li>
<li><a href="https://store.arduino.cc/arduino-micro">Arduino Micro</a></li>
<li><a href="https://store.arduino.cc/usa/arduino-pro-mini">Arduino Pro Mini</a></li>
<li><a href="https://store.arduino.cc/arduino-nano?queryID=undefined">Arduino Nano</a></li>
<li><a href="https://store.arduino.cc/arduino-leonardo-with-headers">Arduino Leonardo</a></li>
<li>any other Arduino module not on the list (see Supported Modules)</li>
</ul>
</div>
<h2>modules drivers</h2>
Before Mobiflight can see modules, you need to install the driver corresponding to your board.
<li><b>Originals Arduino Boards</b></li>
You need to install Arduino IDE --> <a href="https://www.arduino.cc/en/software">DOWNLOAD</a><BR />
<li><b>Chineses boards with CH340G</b></li>
You need to install CH340G driver --> <a href="http://www.wch.cn/download/CH341SER_ZIP.html">DOWNLOAD</a>
<p>
<p>
In general, you can use all available I/O pins as digital pins.
<p>Analog pins are required to connect analog input devices like potentiometers.
<p>Pins 0 and 1 cannot be used in Mega and Uno boards, because they are used for USB port communication.
However, these pins 0 and 1 can be used in the Pro Micro board.
<p>Mobiflight can control the PWM function in PWM enabled pins.
</p>