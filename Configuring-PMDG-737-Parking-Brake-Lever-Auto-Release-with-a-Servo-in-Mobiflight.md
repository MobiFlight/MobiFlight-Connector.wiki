The PMDG 737 parking brakes require the pilot to fully press the foot pedal brakes and pull the lever in order to engage the brakes.  To disengage, the pilot just has to fully press one or both of the pedals and the hand lever is automatically released.  A servo motor can be used to release the lever mechanism.  This tutorial objective is only to show how to configure Mobiflight to send the command to activate a servo motor.

![image](https://user-images.githubusercontent.com/86563553/193432871-5e9a00f3-220c-40c4-a3b6-1f1826114ea1.png)

We shall not cover in this tutorial how to connect a mini servo motor to an Arduino board other than to show the following self explanatory image.  If necessary, please refer to other tutorials that explain this in more detail.

![image](https://user-images.githubusercontent.com/86563553/193433057-827ebd33-54c9-4268-bacf-ed253248cc7e.png)

***BASIC APPROACH***

```
(A:BRAKE PARKING POSITION, position) s0 (L:myLastPosition) != if{ 
l0 (>L:myLastPosition) l0 0 == if{ 
(L:myTimer) 0 == if{ 100 (>L:myServo) 
(E:SIMULATION TIME, second) 5 + (>L:myTimer) } } }

(L:myServo) 100 == if{ 
(E:SIMULATION TIME,second) (L:myTimer) > if{
0 (>L:myServo) 0 (>L:myTimer) 0 (>L:myServoTrigger) } } 
 
```