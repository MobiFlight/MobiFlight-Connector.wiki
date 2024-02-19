If you like flying general aviation airplanes you might like to have a magneto-/starter switch. Here is a short tutorial on how to do this with MobiFlight.

# The hardware

There are 12 position rotary knobs with the name _RS26_. They are delivered with a small ring which can be used to limit the rotary to e.g. 5 positions which is needed for a starter switch: off, right mag, left mag, both mags, start.

Various platforms may offer these switches: [AliExpress](https://de.aliexpress.com/item/1005006273856670.html?src=google&aff_fcid=c7cf11da980243098b8b5cca912593a8-1708360352676-02836-UneMJZVf&aff_fsk=UneMJZVf&aff_platform=aaf&sk=UneMJZVf&aff_trace_key=c7cf11da980243098b8b5cca912593a8-1708360352676-02836-UneMJZVf&terminal_id=30499c95cb8c424ba6c84ffc56adcd0c&afSmartRedirect=y&gatewayAdapt=glo2deu), Ebay, Amazon and many other. I selected a _1 pole 12_ variant.

Take of the nut and the small ring with a little bent marker. Turn the rotary full counter clockwise. Place it that the little marker will be put into the hole numbered with a _5_. Attach the nut to prevent the limiter from hopping out of its position. Now the rotary will only have 5 positions.

![TestBoard-StarterSwitch-Rotary](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/1b2b2fc1-b5ee-4916-8d18-09c961c3077f)

# The wiring

In the middle of the switches there is a pin labeled _A_, this is the common ground pin for all other pins. The terminals are numbered from 1 to 12. For the data pins, connect the terminals 1 to 5 to arduino ports. In the sample the odd Arduino pins 45 to 53 where chosen.

![TestBoard-StarterSwitch_Steckplatine](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/6ded3437-04da-443c-82a6-62b93e257efe)

# The module setup

Create a _Button_ for each of the connected pins and upload the configuration to your Arduino.

![TestBoard-StarterSwitch-ModuleSettings](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/81b32e18-6e6d-4921-b2ab-84a38b624a55)

It should look like this:

![TestBoard-StarterSwitch-Rotary-Setup](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/4d52dd50-e5da-44d9-886d-2f44100455b4)

# The input configuration

Create one configuration line for each of the _buttons_. With my wiring, when looking from top onto the switch, the leftmost position is _Button5_ (magnetos off) and the rightmost position is _Button1_ (start).

For each of the buttons open the configuration. Assing the magneto/starter events to the _On Press_ page of every button.

![TestBoard-StarterSwitch-ButtonSettings-2](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/6595b34d-404b-4792-a373-e002364fa7e5)

# Possible issues

Typically the magneto positions off, right, left and both are easy to implement. You may encounter issues for the _start_ position. Especially aircraft models with sophisticated realism options (like the WBSim C172, A2A PA24 Comanche, Flysimware Cessna 414, ...) may need special events for the starter. The default K-Event (like shown in the above screenshot) might disengage the starter _before_ the engine fires. In this case you might try assigning `1 (>K:SET_STARTER1_HELD)` for the _On Press_ and `0 (K:SET_STARTER1_HELD)` for the _On Release_ page. But it might be that the aircraft needs further signals to be set.

# Enjoy

Start the simulator and enjoy having a physical switch for your magnetos and starter.
