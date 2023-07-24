# Process Overview

## Ultimate Goal
This tutorial will walk through the process of displaying the V/S value from the FBW (FlyByWire) A32NX project's Airbus A320. Following this tutorial will demonstrate the usage of MobiFlight Preconditions and combining multiple values onto a single LED module.

The results will yield:

![](https://user-images.githubusercontent.com/2242776/127072313-ab48d102-12cc-4b1d-92bc-56884d51d162.jpg)

This will be accomplished by composing multiple MobiFlight data elements:
* Negation of the displayed value without moving the numerical data
* Small zeros in the tens and ones digits
* The appropriate "dashes" placeholder when V/S is managed

## Prerequisites
This tutorial assumes you already have a working MobiFlight installation and have gone through the [[Example 7 segment display]] example.

Hardware needed:
* 7 segment LED module
* A MobiFlight supported Ardunio

Software:
* Microsoft Flight Simulator 2020
* [FlyByWire Simulators A32NX Mod](https://flybywiresim.com/a32nx/)

## Data Elements to be Used
Here are the data elements we'll need to create our composite display. Each one will be explained in more detail in the Implementation section below. We're going to be placing different sources of data into specific LED characters within the same LED module.
| Logical Element | SimConnect Variable | Transform | Comparison Settings<sub>1</sub> | Usage | LED Range | Precondition |
| --- | --- | --- |  --- |  --- |  --- | --- |
| V/S Rate | (L:A32NX_AUTOPILOT_VS_SELECTED) | Abs($/100) | | Sim value for V/S | 2-3 | V/S is Managed = 0 |
| V/S Rate (Dashes) | | | Literal '--' | Sim value for V/S | 2-3 | V/S is Managed = 1 |
| V/S Small Zeros | | | Literal 'oo' | Two lower case o's (not zeros) | 4-5 | V/S is Managed = 0 |
| V/S Small Zeros (Dashes) | | | Literal '--' | Placeholder when V/S is Managed | 4-5 | V/S is Managed = 1 |
| V/S Sign | | | Conditional literal '-' | Indicates when a V/S rate is negative | 1 | V/S is Managed = 0 |
| V/S Sign (Dashes) | | | Literal '-' | Placeholder when V/S is Managed | 1 | V/S is Managed = 1 |
| V/S is Managed | (L:A32NX_FCU_VS_MANAGED) | | | Indicates is the FCU is managing our V/S | | |

<sub>1</sub>The literal values *must* include the single quotes (e.g. '--') to prevent excessive error messages in the MobiFlight Connector console when debugging.

Important: We can't use a single instance of the dashes placeholder ('------') for all characters due to the behavior of MobiFlight preconditions. We need to have a value/placeholder pair for each range of LEDs (i.e. "V/S Rate" and "V/S Rate (Dashes)")
 
# Implementation
We'll walk through the initial setup process and a few item mappings.

First, we'll want to ensure we have the LED module configured. This can be accessed under the menu item Extras -> Settings, then click on the MobiFlight Modules. You should see that your Output is configured with the appropriate settings. In this example, we'll use the Name "VS Display".

![image](https://user-images.githubusercontent.com/2242776/127073438-ec043f98-6d1e-4958-9101-070d5d77edec.png)

## V/S Rate

Following the table above (Data Elements to be Used), create a new Mapping with the description "V/S Rate", using the SimConnect variable of "(L:A32NX_AUTOPILOT_VS_SELECTED)". Since the value is always represented in hundreds, we want to disregard the sim's tens and ones values by dividing the value by 100. Furthermore, we are going to manually provide our own sign value, since MobiFlight would shift the underlying values to the right in our display to accommodate the negative sign. Therefore, we'll include a transformation of Abs($/100).

![image](https://user-images.githubusercontent.com/2242776/127074088-42fdca15-fe17-4e91-af2f-38945be59f76.png)

Now we specify the LCD module we previously created and map it to the appropriate LED Range, being sure to check "Use Left Padding" with the value of "0" (so a transformed value of 2, for example, would display as 02):

![image](https://user-images.githubusercontent.com/2242776/127074400-77cba44a-ae5b-4992-92fd-bce56c297097.png)

This is a good time to check that your display is functional, it displays the thousands and hundreds places, and does *not* display a negative sign at this point. It should look like this:

![image](https://user-images.githubusercontent.com/2242776/127075634-2aed0e7c-4752-453e-b8a6-371319a96fdf.png)

## V/S Negative Sign
Now let's create a new Mapping with the description "V/S Sign". For this mapping, use the SimConnect "(L:A32NX_AUTOPILOT_VS_SELECTED)" once again. Under the Compare tab, display a negative sign if the value is less than zero, otherwise a blank string value of one space " " without the quotes. (You can see that there's a blank space entered into the "else set to" field directly before the cursor in the following screenshot)

![image](https://user-images.githubusercontent.com/2242776/218183528-529b01bc-4281-428e-b704-7f31f6fe561e.png)

Under the Display tab, specify digit 1 for the position.

![image](https://user-images.githubusercontent.com/2242776/127075169-f53714d9-13a7-43ca-999b-b055b7b3ac73.png)

You can now test that the negative sign appears appropriately in position one when changing your V/S Rate to a negative value within the sim.
![image](https://user-images.githubusercontent.com/2242776/127075512-344b0c27-7c24-4934-af0e-598ed590dfa7.png)

## Small Zeros
This is an easy one. Create a new Mapping, "V/S Small Zeros", choose SimConnect as the Variable Type, but don't specify any variable, since we're going to show a literal value. Under the "Compare" tab, change the "Comparison Settings" to display 'oo' (two lower case o letters from the alphabet) if the "current value is" equal to zero (always true in this case).

![image](https://user-images.githubusercontent.com/2242776/127075897-2b673d95-9ef3-4c19-93ee-3e64eb8b70c7.png)

Then go to the "Display" tab and specify the positions as 4 and 5:

![image](https://user-images.githubusercontent.com/2242776/127075935-d91d5eb5-dc7c-47f8-b7f7-1defbe9ee4f4.png)

At this point you should see this when running the configuration and setting a negative V/S value within the sim:

![image](https://user-images.githubusercontent.com/2242776/127076066-ab9af7c5-78cd-49aa-87ff-978c51a4d6c8.png)

## Managed V/S
Almost there! Now we want to replace the displayed values with dashes if the V/S is managed. NOTE: We cannot replace all the LED character positions at the same time. This must be done in a manner that "pairs" the managed and non-managed mode for each of the field groups: 1, 2-3, 4-5.

First, we create a Mapping to determine if V/S is managed. Create an Output Configuration "V/S is Managed", using the SimConnect variable of "(L:A32NX_FCU_VS_MANAGED)"

![image](https://user-images.githubusercontent.com/2242776/127076314-ff92ed40-d245-46bb-9ec8-d2e3b7061fd4.png)

Now that we have this, you can use it to create preconditions (in pairs) to swap out each of the field groups with literal dashes in managed mode. We'll walk through this for one of the fields, V/S Rate (characters 2-3).

Edit the "V/S Rate" mapping, and add a precondition to only process the mapping when "V/S is Managed" is equal to 0:

![image](https://user-images.githubusercontent.com/2242776/127076907-d31ede22-7fd6-423a-9bc7-cbd105eee406.png)

Now we pair it with a literal '--' value (two dashes, since the field we're going to replace is two digits long). Create a new mapping, "V/S Rate (Dashes)", SimConnect type with no Variable specified, using the same "comparison" trick shown above (for the small zeros) to display two dashes:

![image](https://user-images.githubusercontent.com/2242776/127076704-7643928d-aa3b-4582-9b3c-cf1d85160886.png)

Under the display tab, choose the same display fields to which we are "pairing" the value:

![image](https://user-images.githubusercontent.com/2242776/127076791-9570cbcd-31d2-4108-9f8f-2f4a2e9764b0.png)

And then under the precondition tab, indicate this configuration is only evaluated when "V/S is Managed" is equal to 1:
![image](https://user-images.githubusercontent.com/2242776/127076836-9326c4f2-02b5-4bde-a766-f48a8e201d87.png)

This is a good time to test that the V/S Rate field (digits 2-3) are correctly replaced with dashes when the V/S Rate is in managed mode:

![image](https://user-images.githubusercontent.com/2242776/127077111-b0b38b7a-e027-409a-9652-66ba30379eaa.png)

## Complete the Remaining Placeholders
Now, you'll need to repeat the previous logical steps (in the "Managed V/S" section) for all the other field groups: V/S Sign (character 1) and V/S Small Zeros (characters 4-5). Be careful that you choose the appropriate number of dashes to replace in your placeholder pair for each field group.

## Wrapping Up
Once you've completed the process, you should have a V/S indicator that maps exactly to the sim, with the exception of the plus sign for positive climb rates (you can't display them on a normal 7-segment LED display).

Happy flying!