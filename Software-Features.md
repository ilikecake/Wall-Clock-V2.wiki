The software runs as a systemd daemon. Aside from setting the time on the display once per minute, it does a few other things:

## Connect to an MQTT server
I intend to integrate this clock into [Home Assistant](https://www.home-assistant.io/), however any MQTT server can receive the data from this device, as long as it is listening on the topics defined in the .ini file. The software attempts to catch errors when trying to connect to the MQTT server (Server missing, wrong password, etc...). It will retry the connection once per hour. I have not done extensive testing on this feature, but it seems to work.

## Poll the Sensors
The sensors are polled once per minute. The measured values are reported to the MQTT server that is set up in the `wall_clock.ini` file. Reported values are
* Temperature: Room temperature measured from the BME280 sensor
* Pressure: Barometric pressure measured from the BME280 sensor
* Humidity: Room humidity measured from the BME280 sensor
* Light Level: Light level in the room measured from the VEML7700 sensor.
* CPU temperature: Temperature of the Raspberry Pi CPU core. The CPU has a built in temperature sensor.
* AC Power Detect: Indicates the presence of power on the 5V line from the power entry. False on this topic indicates the device is on battery power.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/home-assistant-report.JPG" height="200">

## Update RGB LED
The device listens for messages on a MQTT topic (default: `home/status/`) and sets the RGB LED color and brightness based on these messages. The intent of this LED is to allow Home Assistant to report things to people that view the various devices. The LED is updated at the tick rate of the main loop (default: 1/sec).

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/status-led-software.JPG" height="200">  <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/status-led-hardware.JPG" height="200">

(My camera does not take good pictures of the LED, the color is much more noticeable in person.)

## Monitor power status
The software monitors the status of the incoming power and battery. The status of these are polled at the tick rate of the main loop (default: 1/sec). The status of the incoming power (from the USB port) is reported to the MQTT server. the LBO (low battery indicator) from the Powerboost is monitored, and after a certain number of consecutive readings (default is 10), the device performs a shutdown. If the device is shutdown in this manner, it may require the power switch to be toggled before it will restart. This feature needs to be tested more, but appears to work.

## Catch I2C errors and retry
On my test device, I saw an occasional error when communicating on the I2C bus to the display. The software gracefully handles these occasional errors by reporting the error and retrying the I2C transaction. It will retry the transaction 10 times. If it fails after 10 retrys, it will blank the display and exit. To view the log for the device use `journalctl -u wallclock.service -b` Errors are reported in the following format.
```
Feb 05 12:31:00 WallClock2 python3[480]: I2C Error #0 in UpdateDisplay
```
Error # will increment for subsequent errors. On my test device, I saw an I2C error roughly once per hour. I need to do more trouble shooting on the device to figure out why it has these errors, but this workaround seems to keep the device running. 

Update: I found the problem with the I2C communication. It was a level translation problem between the Pi and the display. The new version of the PDU (V2.1) contains the correct level translation hardware to fix this problem.