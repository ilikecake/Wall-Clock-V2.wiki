Full instructions for how to set up [Home Assistant](https://www.home-assistant.io/) is beyond the scope of this wiki. Below are some general notes on the basics of setting it up for this device.

## Install the MQTT server
The home assistant devs change the UI very often, so the exact steps to do this may be out-of-date. At the time of writing, to install the MQTT server:
* Click 'Configuration' on the left sidebar.
* Click 'Devices and Services'.
* Make sure you are on the 'Integrations' tab. Check this on the upper section of the UI.
* If you don't see `Mosquitto broker` on the list of integrations, click 'Add Integration' on the lower right of the window.
* Scroll down to `MQTT` on the screen that pops up.
* Choose a port, username, and password. You will need to enter these settings into the .ini file of this software to get the server and client to talk to each other.

## Set up the MQTT topics
You will want to add the following to the various sections of the `configuration.yaml` file. If these sections do not exist in the file, you can create them. If they exisit, just add the stuff after the header to that section. The .yaml file is white space sensitive, so make sure you have the same number of blank spaces on each line or things won't work.

You can change the 'name' entries to whatever you want. More descriptive names than what I show might be nice, for example "Living Room Clock" or something. Up to you.

The topic settings need to match what you chose in the .ini file of this device.

### Sensors
Setup for the analog sensors on the device.
```
sensor:
  - platform: mqtt
    state_topic: "home/clock1/temp"
    name: "Clock1 temp"
    unit_of_measurement: "F"
    unique_id: "home/clock1/temp"
    
  - platform: mqtt
    state_topic: "home/clock1/pressure"
    name: "Clock1 pressure"
    unit_of_measurement: "hPa"
    unique_id: "home/clock1/pressure"
    
  - platform: mqtt
    state_topic: "home/clock1/humidity"
    name: "Clock1 Humidity"
    unit_of_measurement: "%"
    unique_id: "home/clock1/humidity"
    
  - platform: mqtt
    state_topic: "home/clock1/light"
    name: "Clock1 light level"
    unit_of_measurement: "lux"
    unique_id: "home/clock1/light"
    
  - platform: mqtt
    state_topic: "home/clock1/CPUTemp"
    name: "Clock1 CPU Temp"
    unit_of_measurement: "F"
    unique_id: "home/clock1/CPUTemp"
```

### Binary Sensors:
Setup for a binary sensor that indicates whether the device is on AC or battery power.
```
binary_sensor:
  - platform: mqtt
    name: "Clock1 On Battery"
    state_topic: "home/clock1/HasPower"
    payload_on: "TRUE"
    payload_off: "FALSE"
    availability:
      - topic: "home/clock1/availability"
        payload_available: "online"
        payload_not_available: "offline"
    qos: 0
    device_class: power
```

### Light
Setup for the RGB status LED.
```
light:
  - platform: mqtt
    name: "Status RGB LED"
    state_topic: "home/status/light/status"
    command_topic: "home/status/light/switch"
    brightness_state_topic: "home/status/brightness/status"
    brightness_command_topic: "home/status/brightness/set"
    rgb_state_topic: "home/status/rgb/status"
    rgb_command_topic: "home/status/rgb/set"
    state_value_template: "{{ value_json.state }}"
    brightness_value_template: "{{ value_json.brightness }}"
    rgb_value_template: "{{ value_json.rgb | join(',') }}"
    qos: 0
    payload_on: "ON"
    payload_off: "OFF"
    optimistic: true
```