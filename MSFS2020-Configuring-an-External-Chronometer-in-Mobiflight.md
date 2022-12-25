### WORK IN PROGRESS -- COME BACK LATER

The purpose of this tutorial is to show how to configure a virtual Chronometer for your Mobiflight panel.  This virtual device will be independent of the virtual cockpit in MSFS2020, but with minor additions, could be made to synchronize with the sim.  However, we will not cover how to do in this document.  We will only focus on the chronometer function: starting, stopping and resetting the timer and displaying minutes and seconds in a 7-segment module.

We will take as model for the behavior of our chronometer the unit found in the FBW A320 aircraft.  The chronometer in this airplane has only two buttons: one for Start/Stop and one for Reset. The Reset button restarts the time count if the timer is running or will turn off the display if the timer is not running (Stop mode).  The display is of minutes and seconds in a four-digit display.

![image](https://user-images.githubusercontent.com/86563553/209477688-67cee1e4-8da7-4938-8fa8-1552ef0d8df4.png)

**Hardware side**

You will need the following parts to build this chronometer:
```
1 Mobiflight compatible Arduino board (Mega, Uno, or Pro Micro)
2 button switches
1 8-digit 7-segment module (only four digits are required)
wiring as required
```
We assume you are familiar with how to wire the hardware.  If not, there are other tutorials that cover these details.

**Mobiflight Configuration**

**Start/Stop Button input**

![image](https://user-images.githubusercontent.com/86563553/209480356-45ce6711-67ba-482d-93bb-5ceec8e9e10d.png)

On press
```
 (L:myChrRun) ! s0 (>L:myChrRun) (L:myChrTime) -1 == if{ 0 (>L:myChrTime) }
   l0 if{ (E:SIMULATION TIME, second) 1 + (>L:myChrStart) }
      els{ 0 (>L:myChrStart) }
```

**Reset Button Input**

![image](https://user-images.githubusercontent.com/86563553/209480346-c46f1cff-cfd4-4fb6-be6c-cdc5a31f6d08.png)

On press
```
(L:myChrRun) if{ 0 (>L:myChrTime) (E:SIMULATION TIME, second) 1 + (>L:myChrStart) } 
els{ -1 (>L:myChrTime) } } 
```

**7-Segment Output Display**

![image](https://user-images.githubusercontent.com/86563553/209480337-4a4c91c2-1d10-4792-83fe-9d59c2d274df.png)

```
(L:myChrRun) if{ (E:SIMULATION TIME, second) (L:myChrStart) > if{ 
   (L:myChrTime) 1 + (>L:myChrTime) 
   (L:myChrStart) 1 + (>L:myChrStart) } }
(L:myChrTime)
```

Transform
```
if($=-1,'    ',Floor($/60%60)*100+$%60)
```

