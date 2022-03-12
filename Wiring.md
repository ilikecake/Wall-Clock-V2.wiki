On this page I will give information on how to wire the clock. I give approximate wire lengths, but you will want to partially assemble the device as you do the wiring in order to get the wire lengths right.

## Wiring Overview
A wiring diagram is shown below.

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_overview.jpg" height="400">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_overview.jpg)

To wire this, I used 24 gage wires for the power, and 30 gage wires for the data. Total power consumption of the device is <= 150mA, so 24 gage wires are probably not required for the power lines. I recommend partially assembling the device as you do the wiring in order to determine proper lengths for the wires. You don't want to end up with a lot of extra wire inside the clock or you will have trouble finding a place for all of it.

## PowerBoost Wiring
Solder wires to the PowerBoost to attach it to the power inlet, switch, and JST PH cable. Approximate wire lengths are

* Power Inlet: 3"
* Switch: 4"
* JST PH Outlet: 6"

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_powerboost_1.jpg" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_powerboost_1.JPGjpg) [<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_powerboost_2.jpg" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_powerboost_2.jpg)

## Display Wiring
Cut one of the four wire JST SH (the smaller connector) cables and solder it to the LED display. Approximate length is 3". Note, you will want to solder the 5V wire to both the V_IO and 5V holes on the display PCB.

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_display_1.jpg" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_display_1.JPGjpg) [<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_display_2.jpg" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_display_2.jpg)

## Sensor Wiring
Wire the sensors together and to the JST SH cable. You can use both 3.3V and GND holes on the BME280 PCB to make the wiring easier. I strongly suggest you set the devices into place when wiring them together, the wires between the two sensors can be very short. The length of wire from the BME280 to the connector should be about 5.5".

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_sensor_1.jpg" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_sensor_1.jpg) [<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_sensor_2.jpg" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_sensor_2.jpg)

## PDU Wiring
Solder the Neopixel and the large capacitor to the PDU PCB using short lengths of wire. Wire lengths should be approximately
* Capacitor: 1.5"
* Neopixel: 3.5"

[<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_PDU_1.jpg" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_PDU_1.jpg) [<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_PDU_2.jpg" height="300">](https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/wiring_PDU_2.jpg)