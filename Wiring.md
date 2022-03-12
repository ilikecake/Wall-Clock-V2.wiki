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