This page will describe the flipper subsystem available within the Atlantis Pinball Framework.

## Flipper Types
Atlantis offers two different flipper subsystems currently. These two types are:
* Dual coil flippers
* PWM flippers

### What is the difference between the two?
Dual coil flippers are self-explanatory, they have two coils. This is the typical configuration found within commercial pinball machines. The two coils are wound together in parallel in order to provide two different power levels. One coil is meant for the initial powerful flip, while the other is meant for holding the coil up without burning it out and creating a lot of problems.

PWM flippers on the other hand can use one or two coils - however, the Atlantis implementation uses just the one. Pulse-width modulation (or PWM for short) is a method of voltage/current control where the voltage is alternated between the positive supply voltage and ground rapidly in order to average out to a desirable voltage/current. This means that you can use just one coil at full power for the initial flip and then enable PWM to the coil to regulate its current (this will thereby prevent the coil from burning out).

## Dual Coil Flippers

### DeviceTree properties:
* flipper-name
  * Type: String
  * Required: True
  * Description: Name of the flipper
* switch-gpios
  * Type: Phandle Array
  * Required: True
  * Description: GPIO used to detect flipper button press
* switch-debounce:
  * Type: Int
  * Required: false 
  * Default: 20
  * Description: Software debouncing timer length (in ms)
* high-power-coil-gpios:
  * Type: phandle-array
  * Required: false
  * Description: GPIO pin used to supply power to the high power flipper coil
* low-power-coil-gpios:
  * Type: phandle-array
  * Required: false
  * Description: GPIO pin used to supply power to the low power flipper coil
* eos-gpios:
  * Type: phandle-array
  * Required: false
  * Description: GPIO to swap to low power coil (optional)
* coil-timeout:
  * Type: int
  * Required: true
  * Default: 50
  * Description: High power coil on time in ms before timeout