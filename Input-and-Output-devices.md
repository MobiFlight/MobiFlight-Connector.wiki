The following device types are currently supported by the MobiFlight firmware:

## Input devices
Input devices are all kinds of devices that allow a user to trigger an input event through a hardware device.

### Buttons and Switches
You can use any kind of buttons and switches. There are many forms and shapes:
* Push buttons
* Tactile switches
* Micro switches
* Toggle switches
* Kill switches

Switches comes as momentary buttons (push button), latch buttons (they stay pressed) or switches that have a handle that you can flip, where the position also can be momentary (ON), or stays ON. There are typical configurations for such switches:
* ON-OFF - These switches require one input pin. The handle can be moved in ON position or in OFF position providing a low or high signal to the MobiFlight Board.
* ON-ON - These switches require two input pins. The handle can be set to two different positions (on and off) but both have their own high signal. 
* (ON)-OFF - Switch requires one input pin. On position is only momentarily as long as user holds the switch in the ON-position. On releasing the handle, the switch will go back to the OFF position.
* ON-OFF-ON - These switches require two input pins. The handle can be set to three different positions ("on" on one side, off in the middle, "on" to other side). 
* (ON)-OFF-ON -These switches require two input pins. One On position is momentarily only as long as the user holds the switch. On release the switch snaps back to the OFF (middle) position. The opposite ON-position is a permanent position. This switch is used, e.g. for APU switch in the B737.
* (ON)-OFF-(ON) -These switches require two input pins. Both "On" positions are momentarily only as long as the user holds the switch. On release the switch snaps back to the OFF (middle) position. This switch can be used as trim switch or flaps switch.

### Encoders
Encoders are important for building cockpits because many avionics use them.

#### Device Settings
<img src="images/input-type-encoder.png" width="400" />

**Pin Settings**
* Left Pin
* Right Pin

**Type**
* 1 detent per cycle (00)
* 1 detent per cycle (11)
* 2 detents per cycle (00, 11)
* 2 detents per cycle (01, 10)
* 4 detents per cycle

**Name**
* The name of the device (max 16 characters)

#### Events
Encoders support the following events
* **onLeft** - triggered on every detent when encoders turns left
* **onLeftFast** - triggered when encoders is turned left fast (multiple detents per second)
* **onRight** - triggered on every detent when encoders turns right
* **onRightFast** - triggered when encoders is turned right fast (multiple detents per second)

#### Devices
* Single Shaft Encoders
* Dual Shaft Encoders

### Analog inputs
Analog input devices can be connected to the analog pins of your MobiFlight Board. An analog input device will vary the voltage between 0-5V at the respective pin which will translated into a **value between 0 and 1024**.

#### Device Settings
<img src="images/input-type-analog-input.png" width="400" />

**Pin Settings**
* Pin - Only allows to choose from the analog pins that are available.

**Sensitivity**
* Can be set from high (1) to low (20) - the value indicates how much the value has to change at the analog input to actually trigger an input event. The smaller the value, the more events are triggered.

**Name**
* The name of the device (max 16 characters)

#### Events
Analog input devices provide the following events
* **onChange** - is triggered when the input value changes (depending on sensitivity setting)
and you can reference the current value by using the @-Symbol.

#### Devices
* **Potentiometers** are the typical device that you can connect via an analog input.

### Analog inputs
Analog input devices can be connected to the analog pins of your MobiFlight Board. An analog input device will vary the voltage between 0-5V at the respective pin which will translated into a **value between 0 and 1024**.

#### Device Settings
<img src="images/input-type-analog-input.png" width="400" />

**Pin Settings**
* Pin - Only allows to choose from the analog pins that are available.

**Sensitivity**
* Can be set from high (1) to low (20) - the value indicates how much the value has to change at the analog input to actually trigger an input event. The smaller the value, the more events are triggered.

**Name**
* The name of the device (max 16 characters)

#### Events
Analog input devices provide the following events
* **onChange** - is triggered when the input value changes (depending on sensitivity setting)
and you can reference the current value by using the @-Symbol.

#### Devices
* **Potentiometers** are the typical device that you can connect via an analog input.

### Input Shift Registers
Input Shift Registers allow to increase the number of buttons.

#### Device Settings
<img src="images/input-type-shift-register.png" width="400" />

**Pin Settings**
* Latch
* Clock
* Data
* \# of 8 bit registers

**Name**
* The name of the device (max 16 characters)

#### Events
Input Shift Registers support the the same events like a button.

#### Devices
* SPI input shift register, e.g. 74HC595

### Multiplexer
Multiplexer allow to increase the number of buttons.

#### Device Settings
<img src="images/input-type-multiplexer.png" width="400" />

**Pin Settings**
* S0, S1, S2, S3 - these are the channel select pins. You define these pins only once per MobiFlight board.
* Data - the data pin. Every additional multiplexer defines their own data pin.
* Type - select whether you have a 8bit or 16bit multiplexer, default is 16bit

**Name**
* The name of the device (max 16 characters)

#### Events
Input Multiplexer support the the same events like a button.

#### Devices
* 74HC4067 (16-bit multiplexer)

## Outputs
### Simple output such as LEDs
### 7 segments modules base on MAX7219 chip only
### Servos motors
### Stepper motors
### LCD displays
### PWM output (since 8.2.0.5)
