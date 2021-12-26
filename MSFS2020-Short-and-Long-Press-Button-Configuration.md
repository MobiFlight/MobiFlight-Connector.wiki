### How to do a Short and Long Press Button Configuration

This RPN trick is also included in the RPN Tips and Tricks document. It has been revised to present the simpler form of this setup first and the more complex form, which utilizes an output config, second.  A very similar technique (simpler form) has been found already being used in the simulator RPN code. Some airplanes have controls with two different functions for a short versus a long press of a button. At the time of this writing, Mobiflight 9.0.0 does not have this function, although it is planned for a future release. Meanwhile, here is a way to hack this functionality. It is not pretty, but it works.

### Simple Technique - One Input Config

The simple form can be used whenever you wish to execute two different events just one time.  One will execute if you do a short press, the other will execute if you do a long press.  For this example we will setup the short press to be a button press shorter than 0.25 seconds.  The long press will be 0.25 seconds or longer. To keep things simple, we will have a short press event that just increments a L: variable by one with each short press and a long press event that sets the same variable back to zero.  Please note that the same technique can be used to call any A: or L: variables and any H: or K: event defined in the simulator.

We will define code for both the On Press and the On Release events of a button input config.  Begin by creating a new input config in MF Connector.  Any name can be used, for this example let's name it "Short Long Press". The simple form of this technique uses only this input config.

For the button ON PRESS event:

`(E:SIMULATION TIME,second) 0.25 + (>L:myTshort)`

This short code sets a timer when the button is pressed). We read the current simulation time, add 0.25 seconds to it and store it in another user Lvar: myTshort. The 0.25 seconds is the minimum amount of time the button must remain pressed, in order to trigger the long press event. It is added to the current time to store the time limit for the short press. You can adjust this to your own preference, but 0.25 seems to work fairly well.

For the button ON RELEASE event:

`(E:SIMULATION TIME,second) (L:myTshort) < if{ (L:myShortPress,bool) ++ (>L:myShortPress) }`

`els{ 0 (>L:myShortPress) }`

`0 (>L:myTshort)`

This code is executed when the button is released, indicating the end of the short or long press event. We first check the time elapsed to see if it is less than the time limit stored in "L:myTshort". The short press code is executed only if the button has been pressed for less than 0.25 seconds. Since myTshort has the time limit of the short press, if at the time the button is release, the time is less than the limit, it was a short press. So, the code executes the short press command.  Since this ON RELEASE event is the end of the short or long press event, we reset all the variables used back to 0 and the code is ready for the next button press.

### More Complex Setup for Event Repetition - One Input and One Output config

**WORK IN PROGRESS - COME BACK LATER**

This section expands the simpler form to be able to call an event repeatedly, as long as the button is held pressed.  To achieve this, we will need to use an output configuration in addition to the input configuration used before.  

**Input Config**

The On Press event is virtually identical to the above example, except we will include one additional control variable to flag to the output config that the event has started, so that proper actions are taken in the output config.  We also introduce another time variable Lvar used to control the repetition time of the event in the output config.

For the On Press:

`1 (>L:myBtn) (E:SIMULATION TIME,second) 0.25 + d (>L:myTshort) (>L:myTlong)`

The Lvar to indicate that the button is pressed is set to 1.  The short press time limit is set in the same manner as before and we initialize one additional Lvar to keep track of the repetition times during the long press.

For the On Release event:

`(E:SIMULATION TIME,second) (L:myTshort) < if{ (L:myShortPress,bool) ++ (>L:myShortPress) }`

`0 (>L:myBtn) 0 (>L:myTshort)`

Note that in comparison to the first example, the On Release is a bit simpler, because all of the long press actions will happen in the output config. Since this ON RELEASE event is the end of the short or long press event, we reset all the variables used back to 0 and the code is ready for the next button press.

**Output Config**

The long press is handled in an output config because we need to repeatedly check the time beyond the 0.25 second limit, which cannot be done from an input config. During the entire time of the long press myBtn will have a value of 1. Create an output config and name it "Long Press". We will put some code in the Variable field.

(L:myBtn) (E:SIMULATION TIME,second) (L:myTlong) > and if{

(L:myTlong) 0.5 + (>L:myTlong) (L:myLongPress) ++ (>L:myLongPress) } (L:myLongPress)

The first part of this code checks that myBtn is 1 (button is pressed) and the current time is greater than myTlong. Remember myTlong contains the time limit of the long press, so any time greater means the button has been held for more than the time limit for the long press. So we have a long press. If true, then we execute the long press code. If false, the button is not pressed, so we do nothing and just skip to the end.

The second part of this code is the actual long press event. First the myTlong is increased by 0.5 seconds and stored in myTlong. This is the time limit for the next repetition long press event. In this example we use 0.5 seconds as the repetition time. You can adjust it to whatever suits your application. Do not use values lower than 0.2 seconds (5 repetitions per second) so that the repetition time is comfortably larger than the simulator cycle time. To keep this example simple, the long press event is just increasing a variable by 1, as many times as the event is repeated, while the button is held down. The event shown only increases a variable, but any event can also be executed: setting Lvars, H: or K: events.

In case that the long press event is meant to be run only once (no repetitions while button is pressed) then the output config is not necessary. You can simply add an "els{" clause to the code in the ON RELEASE event.

Example of the input config ON RELEASE code for a once through short and long press:

(E:SIMULATION TIME,second) (L:myTshort) < if{ (L:myShortPress,bool) ! (>L:myShortPress) }

els{ (L:myLongPress) ++ (>L:myLongPress) }

0 (>L:myBtn) 0 (>L:myTshort) 0 (>L:myTlong) 0 (>L:myLongPress)

The code is almost the same as the one presented in the input config above. The only difference is the addition of the els clause that only runs if the time limit for the short press is exceeded. To check that the code works, set up output config to read all the variables used: myBtn, myTshort, myTlong, myShortPress and myLongPress.

Long and short presses could be used also to simulate the push and pull functions of certain encoders like in the A320 airplane. The encoder button could be used to select COM or NAV with short press and Mhz and Khz with a long press. On a simple button, short press could be used to select from a menu, and the long press to return. The possibilities are wide open.
