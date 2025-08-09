So lets make a new project with KiCAD. You will have two files in the project: The _PCB_and the _schema_.

<img width="1066" height="239" alt="image" src="https://github.com/user-attachments/assets/6dbfc21c-e87b-49f0-bf26-54fb643d5266" />

Even though we are looking for a PCB design in the end, we should start with a schema first, to make routing the connections easier later.

So our example is an classic analog audio panel as found on many older GA aircraft:

<img width="712" height="194" alt="image" src="https://github.com/user-attachments/assets/9b16ec40-f04c-4d40-a696-edad550bf54d" />

We can identify the following switches:
- rotary switch with 3 positions for MIC selector
- 9 toggle switches with 3 positions each

And the following leds:
- 3 marker leds

There is also a round thing on the bottom edge of the panel, that could possibly be a photocell to adjust a backlight to turn on when it is dark but lets not go there since it's maybe a bit out of the scope for this tutorial anyway.

So we can identify the following connections:

- GND (of course)
- MIC COM1
- MIC COM2
- MIC EXT

Three positions for each:
- AUTO
- COM1
- COM2
- NAV1
- NAV2
- ADF
- DME
- MKR audio
- Marker lights brightness / test

And the leds:
- Inner marker
- Middle marker
- Outer marker

Most 3-position toggle switches are ON-OFF-ON type, so they use 2 pins. Lets edit the schema and lay this out. When you doubleclick the schema in KiCAD main window, you get the schema editor with an empty page. Lets click the "Add symbol" tool.

<img width="533" height="431" alt="image" src="https://github.com/user-attachments/assets/ddf44ef5-b50a-45dc-b8f3-b4d098330ee2" />

We are laying out _symbols_ at this point, so we need to think of functionality. We have rotary the following types of components:

- Leds
- A rotary switch
- Three position toggle switches

Lets look. You get the "Choose symbol" window that has a ton of components that KiCAD comes with. Lets look up the led first. Typing "LED" in the search field, we see "LED" under "Device" category, this is what we want, and on the right side we have options to select footprints. These are  two things: The _symbol_ is in your _schematic_, and the _footprint_ is what gets placed on the PCB.

<img width="765" height="696" alt="image" src="https://github.com/user-attachments/assets/ab782267-806e-4344-8d5f-41c0eb2a8a14" />

You can pick a footprint from the selector that says "No default footprint" by default. But if you are unsure, just don't pick any at this point, the footprints can be changed later. Sometimes we also need to create our own, which is not impossibly hard either. 

But now we want the regular 5mm leds in this case, since the panel has clearly space for them. There are two main categories for footprints: SMD (surface mount) and THT (through-hole). Look up "LED THT 5mm" that is the most common basic LED. That'll do great here.

Lets place those three leds, click three times on the schematic page.