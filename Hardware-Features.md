## Hanging
The device has two hanging keyholes on the back. They are designed for #8 screws. To hang the device, screw two #8 screws partially into the wall 3.5" apart horizontally. Make sure the two screws are level, or the clock will be crooked on the wall.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-case-back.JPG" height="200">

## Power Switch
The power switch disables the voltage regulator on the Powerboost. When the power switch connects the enable line to ground, the voltage regulator shuts down and power is removed from the device. The switch does not physically remove power from the device, and it does not affect the function of the battery charger on the Powerboost. This means that the battery will charge even if the power switch is off.

In general, you will want to shut down the device in software before using this switch. To do that, log in to the device over SSH and issue the command `sudo shutdown -P now`.