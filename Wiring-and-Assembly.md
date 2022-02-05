On this page I will give information on how to wire the clock and how to assemble the parts. Don't treat this as a step-by-step guide, but more like an overview of the assembly process. You will want to partially assemble the device as you do the wiring in order to get the wire lengths right.

## Wiring
A wiring diagram is shown below.

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring.JPG)

To wire this, I used 24 gage wires for the power, and 30 gage wires for the data. Total power consumption of the device is <= 150mA, so 24 gage wires are probably not required for the power lines. I recommend partially assembling the device as you do the wiring in order to determine proper lengths for the wires. You don't want to end up with a lot of extra wire inside the clock or you will have trouble finding a place for all of it.

When the wiring is complete, you will have a set of devices wired up similar to below.

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wired-devices.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wired-devices.JPG)

## Assembly
To fully assemble the wired device, will follow the general steps below.

### Step 1. Prepare Raspberry Pi
Solder the 2x6 pin male header to the Raspberry Pi as shown. The header goes on the GPIO header side closest to the SD card. This provides access to the 5V and 3.3V power, I2C and several GPIO lines.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/RPi-Install.JPG" height="300">