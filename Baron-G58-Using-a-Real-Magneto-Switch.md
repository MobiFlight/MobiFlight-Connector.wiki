### How to Interface a Real Bendix Magneto Switch for the Baron G58

**WORK IN PROGRESS - COME BACK LATER**

**General Information.** In this tutorial we will use a real airplane Bendix magneto switch to operate the ignition of the Beechcraft Baron G58 in MSFS2020 using Mobiflight.  This task is not easy because a magneto switch does not operate like a regular circuit switch.  To be clear, there is not a 1:1 relationship between the switch positions and the terminal connections.

Here are some photos a how the real magneto switch looks like

![image](https://user-images.githubusercontent.com/86563553/142775223-9de4553f-5399-4cd6-bac2-b9b1c26b4aa3.png)
![bendix magneto switch back](https://user-images.githubusercontent.com/86563553/142776887-bc976895-29c7-46da-8ec1-8fd3275fe97c.jpg)

This is the real wiring diagram of a magneto switch from the manufacturer:

![image](https://user-images.githubusercontent.com/86563553/142777217-9a51b84a-93c9-4832-8950-bc8e8fdfae1b.png)

A magneto rotates with the plane engine and generates a high current and low voltage in its primary coil.  This is transferred to the secondary coil where a low current with high voltage is induced and used to provide the required power to the engine spark plugs.  The magneto switch disables the magneto coils by connecting them to ground. The switch terminals versus the switch positions present this connection scheme:

MAGNETO SWITCH TERMINALS VERSUS SWITCH POSITIONS
--
  | OFF | LEFT | RIGHT | BOTH | START
GND | X | X | X |   | X
L | X |   | X |   |  
LR |   |   |   |   |  
R | X | X |   |   | X
S |   |   |   |   | X
BO |   |   |   |   |  
BAT |   |   |   |   | X

### Wiring the Hardware side

With this information, the wiring diagram to an arduino board is shown below.  Please note we will make five connections to switch terminals: L (left magneto), R (right magneto), S (start engine), BAT (battery) and GND (ground).  The first three terminals will be connected each to one Arduino digital pin.  It can be any digital pin available.  The last two terminals are jumpered together and connected to the Arduino common ground connection.

![image](https://user-images.githubusercontent.com/86563553/142776651-9e7f8bb7-27c8-4e6b-ba8f-25dcd222ea51.png)



