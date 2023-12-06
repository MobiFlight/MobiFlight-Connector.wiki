If using MSFS2020, the Mobiflight WASM module allows the user to create, read and write L: variables, also called "Lvars" for short, inside the simulator.  Please understand these are value storage locations that are kept inside the simulator, not Mobiflight.  This functionality is the main focus of this tutorial.  These user-defined Lvars can be useful in cases where you want to create RPN (Reverse Polish Notation) routines to model or control certain functions, beyond what the simulator does out of the box.

Bear in mind, an alternate method called "Mobiflight Variables" to store and manage values was introduced in Mobiflight version 9.3.0.  These Mobiflight Variables store values locally inside Mobiflight and are used mainly for internal panel control functions and cannot be accessed by the MSFS2020 simulator functions.  You very likely want to use the internal MobiFlight user variables instead of user-defined L-vars for most cases. 

### USER DEFINED L VARIABLES

To put it in simple terms, by just making reference to a valid new Lvar name in any RPN statement sent to the simulator, this variable is automatically created and managed by the simulator.

`(L:_var name_, _unit_)`

Wouldn't you like to create your own variables?  The MF WASM module allows the user to automatically create, read and write to L: type variables (“Lvars”) for his or her own use.  These user Lvars are typically used for precondition evaluation in internal control of Mobiflight configurations, but can also be used to store and retrieve values used in sim side custom events.  This technique is very similar to the use of user offsets in FSUIPC.  Here is a brief explanation of the steps you need to follow:

