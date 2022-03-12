On this page I will give information on how to wire the clock and how to assemble the parts. Don't treat this as a step-by-step guide, but more like an overview of the assembly process. You will want to partially assemble the device as you do the wiring in order to get the wire lengths right.

## Wiring Overview
A wiring diagram is shown below.

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring.JPG)

To wire this, I used 24 gage wires for the power, and 30 gage wires for the data. Total power consumption of the device is <= 150mA, so 24 gage wires are probably not required for the power lines. I recommend partially assembling the device as you do the wiring in order to determine proper lengths for the wires. You don't want to end up with a lot of extra wire inside the clock or you will have trouble finding a place for all of it.

## PowerBoost Wiring
Solder wires to the PowerBoost to attach it to the power inlet, switch, and JST PH cable. Approximate wire lengths are

* Power Inlet: 3"
* Switch: 4"
* JST PH Outlet: 6"

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Powerboost_Wiring_1.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Powerboost_Wiring_1.JPG) [<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Powerboost_Wiring_2.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Powerboost_Wiring_2.JPG)

## Display Wiring
Cut one of the four wire JST SH (the smaller connector) cables and solder it to the LED display. Approximate length is 3". Note, you will want to solder the 5V wire to both the V_IO and 5V holes on the display PCB.

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Display_wiring_1.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Display_wiring_1.JPG) [<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Display_wiring_2.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Display_wiring_2.JPG)

## Sensor Wiring
Wire the sensors together and to the JST SH cable. You can use both 3.3V and GND holes on the BME280 PCB to make the wiring easier. I strongly suggest you set the devices into place when wiring them together, the wires between the two sensors can be very short. The length of wire from the BME280 to the connector should be about 5.5".

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Sensor_wiring_1.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Sensor_wiring_1.JPG) [<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Sensor_wiring_2.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/Sensor_wiring_2.JPG)

## PDU Wiring
Solder the Neopixel and the large capacitor to the PDU PCB using short lengths of wire. Wire lengths should be approximately
* Capacitor: 1.5"
* Neopixel: 3.5"

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/PDU_Wiring_1.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/PDU_Wiring_1.JPG) [<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/PDU_Wiring_2.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/PDU_Wiring_2.JPG)




When the wiring is complete, you will have a set of devices wired up similar to below.

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wired-devices.JPG" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wired-devices.JPG)

## Assembly
To fully assemble the wired device, will follow the general steps below.

### Step 1. Prepare Raspberry Pi
Solder the 2x6 pin male header to the Raspberry Pi as shown. The header goes on the GPIO header side closest to the SD card. This provides access to the 5V and 3.3V power, I2C and several GPIO lines.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/RPi-Install.JPG" height="300">

In this step you will also want to prepare the SD card and verify that the RPi will boot. Details on this can be found in the software section of this guide.

### Step 2. Install the window into the case
Starting with the case front sitting on the table, set the plastic window into the case. Make sure the plastic is clean and that any protective films are removed at this step.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-window.JPG" height="200">

Make sure the window sits flat on the lip of the case. If it is too large, shave down the edges until it fits.

### Step 3. Install the sensors
Install the BME280 and VEML7700 sensors in the left side of the case as shown using three #2 Self Tapping Screws.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-sensors.JPG" height="200">

### Step 4. Install the RGB LED
Install the lightpipe by pushing it in from the outside of the case. The lightpipe is held in place by friction, and should be a tight fit.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-lightpipe.JPG" height="200">

Install the LED by setting it into the outline on the inside of the case and using the small bracket and two #2 Self Tapping Screws to hold it in place.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-LED.JPG" height="200">

### Step 5. Install the display
Set the display onto the window as shown. You will need to install the display at an angle from the left side to clear the back mounting features. The display should sit flat against the window.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-display.JPG" height="200">

### Step 6. Install the midframe
Set the midframe on the display in the orientation shown. Use four #0 SHCS and washers to attach the midframe through the display into the four mounting holes in the front display.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-midframe.JPG" height="200">

### Step 7. Install the Raspberry Pi onto the midframe
Screw the Raspberry Pi to the midframe using three M2.5 screws as shown.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-RPi.JPG" height="200">

### Step 8. Install the Powerboost onto the midframe

Screw the Powerboost to the midframe using two #2-56 screws as shown.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-powerboost.JPG" height="200">

### Step 9. Install the power entry PCB
Screw the power entry PCB to the frame using two #2 Self Tapping Screws. The USB type C port will be a tight fit into the cutout on the case.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-pwr-entry.JPG" height="200">

### Step 10. Install the power switch
Attach the power switch using two #2 FHMS and nuts.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-pwr-switch-inside.JPG" height="200">  <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-pwr-switch-outside.JPG" height="200">

### Step 11. Install the battery into the back.
Set the battery into the case back and attach the battery cover using three #2 Self Tapping Screws. Make sure the wires are exiting as shown below.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-battery.JPG" height="200">

### Step 12. Plug in the battery and secure the back to the front case.
Plug the battery into the powerboost. Depending on the battery charge level and the position of the power switch, the powerboost may start providing power and boot the RPi. There should be no harm in this, but I recommend setting the power switch to keep the system off until after this step.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/inside-assembled.JPG" height="200">

With the batter plugged in, set the back of the case onto the front and secure with four #4 FHMS.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-case-back.JPG" height="200">

Note that in the above picture, I am using the wrong screws to secure the back to the front of the case. I did not have the right screws when I took that picture.

### Step 13. Flip the case over and plug in a power cable.
Flip the device over and plug in a USB type C cable connected to a 5V power supply.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/install-assembled.JPG" height="200">

The battery will start charging (if needed) as soon as the cable is plugged in, regardless of the position of the power switch. If the device is off, you can switch it on using the power switch at this point.
