> [!CAUTION]
> This tutorial is obsolete. See the [updated documentation](https://docs.mobiflight.com/devices/stepper-motor/) to learn how to use stepper motors with MobiFlight.

MobiFlight supports both stepper driver electronics with a separate power supply, and also direct connection of very small (mostly automotive gauge) stepper motors connected directly to the arduino pins. For heavier steppers there are options like the TB6000 controller that on its own end has some flexibility on how it can be connected with differemt types of electronics.

![image](https://user-images.githubusercontent.com/2587818/218672377-62120e83-fd06-4b12-b1e4-6aa9768fcb3a.png)

Here is an example of the wiring to connect an Arduino, TB6600 and a Nema 17 Stepper motor:
![TB6600 Wiring](https://user-images.githubusercontent.com/91763361/218940987-5d8d9cc8-b0e5-4245-84f9-88e0bc2a209c.png)

![image](https://user-images.githubusercontent.com/2587818/218670689-584de52c-0829-446f-b497-6908ba568790.png)

In MobiFlight, use "EasyDriver" mode for setting up the stepper device pins. This mode is selectable from MobiFlight 9.7 onwards.