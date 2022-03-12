Once you have the various parts wired together, you are ready to do the final assembly.

### Step 1. Prepare Raspberry Pi
Solder the 2x6 pin male header to the Raspberry Pi as shown. The header goes on the GPIO header side closest to the SD card. This provides access to the 5V and 3.3V power, I2C and several GPIO lines.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_RPi_header.jpg" height="300">

In this step you will also want to prepare the SD card and verify that the RPi will boot. Details on this can be found in the software section of this guide.

### Step 2. Install the window into the case
Starting with the case front sitting on the table, set the plastic window into the case. Make sure the plastic is clean and that any protective films are removed at this step.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_window.jpg" height="200">

Make sure the window sits flat on the lip of the case. If it is too large, shave down the edges until it fits.

### Step 3. Install the sensors
Install the BME280 and VEML7700 sensors in the left side of the case as shown using three #2 Self Tapping Screws.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_sensors.jpg" height="200">

### Step 4. Install the RGB LED
Install the lightpipe by pushing it in from the outside of the case. The lightpipe is held in place by friction, and should be a tight fit.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_lightpipe.jpg" height="200">

Install the LED by setting it into the outline on the inside of the case and using the small bracket and two #2 Self Tapping Screws to hold it in place.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_LED.jpg" height="200">

### Step 5. Install the display
Set the display onto the window as shown. You will need to install the display at an angle from the left side to clear the back mounting features. The display should sit flat against the window.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_display.jpg" height="300">

### Step 6. Install the midframe
Set the midframe on the display in the orientation shown. Use four #0 SHCS and washers to attach the midframe through the display into the four mounting holes in the front display.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_midframe.jpg" height="300">

### Step 7. Install the Raspberry Pi onto the midframe
Screw the Raspberry Pi to the midframe using two M2.5 screws and the spacer.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_RPi.jpg" height="200">

### Step 8. Install the Powerboost onto the midframe

Screw the Powerboost to the midframe using two #2-56 screws. The powerboost PCB should sit flat on the midframe. The cutout underneath the PCB should allow the wires to exit on the left as show.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_powerboost.jpg" height="200">

### Step 9. Install the power entry PCB
Screw the power entry PCB to the frame using two #2 Self Tapping Screws. The USB type C port will be a tight fit into the cutout on the case.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_pwr_entry.jpg" height="200">

### Step 10. Install the power switch
Attach the power switch using two #2 FHMS and nuts.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_pwr_switch_inside.jpg" height="200">  <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_pwr_switch_outside.jpg" height="200">

### Step 11. Install the PDU.
Arrange the three connectors roughly as shown.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_PDU_1.jpg" height="200">

Plug the JST PH connector from the PowerBoost into the PDU.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_PDU_2.jpg" height="300">

Turn over the PDU and plug it into the header on the Raspberry Pi. Plug in the two I2C cables from the sensors and display. The cable from the display should be plugged into the port labeled '5V I2C'. The cable from the sensors should be plugged into the port labeled '3.3V I2C'.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_PDU_3.jpg" height="300">

Before continuing:
* Verify that the female socket and the male pin header are properly aligned when plugging the PDU into the Raspberry Pi. If they are aligned right, the mounting hole on the PDU should line up with the spacer.
* Ensure the two I2C connectors are plugged into the proper sockets. If you get them backwards you will probably destroy the sensors. 

If everything looks good, use the last M2.5 screw to attach the PDU board to the spacer.

### Step 12. Install the battery into the back.
Set the battery into the case back and attach the battery cover using three #2 Self Tapping Screws. Make sure the wires are exiting as shown below.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_battery.jpg" height="200">

### Step 13. Plug in the battery and secure the back to the front case.
Plug the battery into the powerboost. Depending on the battery charge level and the position of the power switch, the powerboost may start providing power and boot the RPi. There should be no harm in this, but I recommend setting the power switch to keep the system off until after this step.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_battery_plug.jpg" height="300">

With the battery plugged in, set the back of the case onto the front and secure with four #4 FHMS.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_case_back.jpg" height="200">

### Step 14. Flip the case over and plug in a power cable.
Flip the device over and plug in a USB type C cable connected to a 5V power supply.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/assembly_done.jpg" height="200">

The battery will start charging (if needed) as soon as the cable is plugged in, regardless of the position of the power switch. If the device is off, you can switch it on using the power switch at this point.
