When buying one of these LCD displays with I²C adapter you might have asked, how to control the _brightness_ of the display. Here are some ways to do it.

## Brightness vs. Contrast

First of all you should adjust the _contrast_ of the display. This is done using the small trimmer on the I²C adapter. Connect the display to MF, configure the LCD display as an output device and _Run_ the configuration. You should see some test strings. Take a small screwdriver and adjust the contrast until the displayed characters have the color of your choice, but the background isn't too dark.

![i2c](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/2702a3c4-7c6e-4fa0-abe5-e17491a69c1d)

## 1. The jumper

When leaving the connector on the pins labeled with _background brightness_ you will get the maximum background brightness. 

![LCD-Brightness-1_Jumper](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/fa2a0f59-b44b-47d3-a0c6-d8b177d0d994)

## 2. Trimmer

Pull off the connector and attach a rotary potentiometer to these pins. When turning the potentiometer you will see the background brightness changing from full dark to maximum.

![LCD-Brightness-2-poti](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/c77b5458-71fe-4011-8a7b-c72be3848c01)

## 3. Photocell

If you have your fancy day you can replace the rotary potentiometer by a photocell. Doing so the brightness will change according to the envrionmental brightness.

![LCD-Brightness-3-photocell](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/bc7362a6-e76e-4c4e-864d-d0195db7afca)

## 4. PWM

Most interesting is using a PWM pin of the Arduino to control the background brightness. I will combine this using a rotary encoder to control the ouput of the PWM pin. But you can also use some signals of the simulator as input for the PWM pin. Keep in mind that the maximum value for a PWM pin is limited to 255.

### 4.1 Module settings

The setup for the Arduino consists of 
* LCD display on I²C pins of the Arduino (20 & 21 on the MEGA 2560 Rev3)
* The shown pin of the I²C PCB connected to one of the PWM pins (e.g. 7)
* The Rotary to control the output on the PWM using a MF variable (pins 11 to 13)

![LCD-Brightness-4-rotary](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/66e10070-c68c-44dd-9c5c-5c1b0566dc75)

The configuration for the PWM pin is done by adding a _LED / Output_ device on one of the PWM capable pins of your Arduino:

![LCD-pwm-module2](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/7a9ba0ec-d002-420e-87f9-6ee09f3d32b0)

### 4.2 Input settings

We do add a configuration for the rotary encoder to the _Input configs_ page. On the _Input_ tab we choose the action type _MobiFlight - Variable_. The name of the variable can be chosen here. I selected _PwmBrightness_. The _Input settings_ are

* _On Left_: `Max($-1, 0)`
* _On Left (Fast)_: `Max($-5, 0)`
* _On Right_: `Min($+1, 255)`
* _On Right (Fast)_: `Min($+5, 255)`

These will slowly and faster increase/decrease the variable but keep it inside the limits of 0 to 255.

![LCD-pwm-rotary](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/1b1e5ae7-c52f-4f70-b723-b594cfe8bf04)

### 4.3 Output settings

You should already have an output configuration for the LCD display. Now we add a new one which will send the value of the variable to the PWM pin. Create a new row, name it e.g. _display-brightness_ and open the edit dialog.

Choose the type _MobiFlight Variable_ and choose the variable you took for the Rotary. 

![LCD-pwm-output-1](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/5b0cdc59-f244-45a8-9fb6-befd3de2e67f)

On the _Display_ tab you select the _LED / Output_ device and enable the PWM mode. When using the rotary, the value of the variable _PwmBrightness_ will be written to pin 7 and control the brightness of your display. When turning the rotary clockwise/couterclockwise you should see the variable changing on the _Output configs_

![LCD-pwm-output-3](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/8006f079-edec-4284-9075-4db05e0cdf4b)

And that's how it should look like.

![lcd_max](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/c313c576-6a68-49ce-a0b2-6e47c33190b8)
![lcd_mid](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/e7475ce7-b736-4e0f-82b0-d07ad70c3806)
![lcd_low](https://github.com/MobiFlight/MobiFlight-Connector/assets/6040809/a96976e4-7b7b-45cf-9248-5a47036b5a2a)

### 4.3 Considerations

Controlling the variable using a rotary is one way. Another would be to combine some signals like a potentiometer for the radio brightness by your airplane and maybe to combine this with the battery master switch. In such a case you could have the variable set to 0 as long as the master battery is switched off and to control the brightness in a ranged mapped to 5 to 255 for the display brightness.