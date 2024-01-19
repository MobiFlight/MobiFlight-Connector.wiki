The brightness of LEDs and 7-segment modules can be controlled inside Mobiflight.  In this tutorial we will cover how to do this.  We will not get into any details about wiring potentiometer, encoders, LEDs or 7-segment modules, as those topics are covered in other tutorials.

### The Basic Technique

A potentiometer or encoder is used to set the value of either a Mobiflight Variable or a simulator Lvar in MSFS2020, or maybe a dataref in Xplane12.  In many cases this value ranges from 0 to 100.  A typical Mobiflight input config for a MF variable might be this simple formula in the value field:

`@/10.23`

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/86563553/49fe782a-8885-469f-97ed-921075944e00)

