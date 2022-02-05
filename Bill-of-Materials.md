This is a list of all the parts needed to make this project. Many of the smaller parts can be purchased from alternate suppliers. The links provided are one possible source for these parts.

# Commercial Hardware
| Part | Description |
| --- | --- |
| [Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/)<br>Available from multiple places. You want the version without the GPIO header. | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/RPi.jpg" height="100"> |
| [Adafruit 1.2" 4-Digit 7-Segment Display w/I2C Backpack](https://www.adafruit.com/product/1270) | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/1270-04.jpg" height="100"> |
| [PowerBoost 1000 Charger](https://www.adafruit.com/product/2465) | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/2465-08.jpg" height="100"> |
| [Lithium Ion Polymer Battery, 1200mAh](https://www.adafruit.com/product/258) | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/258-01.jpg" height="100"> |
| [VEML7700 Light Sensor](https://www.adafruit.com/product/4162) | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/4162-03.jpg" height="100"> |
| [BME280 Temperature/Pressure/Humidity Sensor](https://www.sparkfun.com/products/13676) | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/13676-01.jpg" height="100"> |
| [Breadboard-friendly NeoPixel](https://www.adafruit.com/product/1312) | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/1312-01.jpg" height="100"> |
| [Power Supply](https://www.adafruit.com/product/1994)<br>The linked part is one of many options. You want at least 2A current capability, and if the power supply has a built in cable, a USB type C connector on the end | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/1994-01.jpg" height="100"> |

# Custom PCBs
Two custom PCBs are required for this project. These PCBs will require a bit of simple SMT soldering to assemble. The links below will let you purchase the PCBs from OSHPark. If you want to go to a different supplier for these, links to the design files can be found on the assembly pages.
| Part | Description |
| --- | --- |
| [Power Distribution PCB](https://oshpark.com/shared_projects/3Y6FiWnK) | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/PDU-PCB.JPG" height="100"> |
| [Power Entry PCB](https://oshpark.com/shared_projects/DeTFANqL) | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/assets/pwr-entry-pcb.JPG" height="100"> |

# Fasteners and misc hardware
Various fasteners are needed to put this project together.
| Part | Quantity | Location |
| --- | --- | --- |
| [#4-40 FHMS, .5” Length](https://www.mcmaster.com/92210A110/) | 4 | Case to back |
| [#4-40 Nut](https://www.mcmaster.com/91841A005/) | 4 | Case to back |
| [#2-56 FHMS, .25” Length](https://www.mcmaster.com/91771A104/) | 2 | Power Switch |
| [#2-56 PHMS, .1875” Length](https://www.mcmaster.com/91772A076/) | 2 | PowerBoost |
| [#2-56 Nut](https://www.mcmaster.com/91841A003/) | 4 | Power Switch, PowerBoost |
| [#2 Self Tapping Screw, .1875” Length](https://www.mcmaster.com/99461A710/) | 10 | Power Entry, Sensors, Neopixel, Battery Holder |
| [M2.5 PHMS, 5mm Length](https://www.mcmaster.com/92000A103/) | 3 | RPi |
| [M2.5 Nut](https://www.mcmaster.com/91828A113/) | 3 | RPi |
| [#0-80 SHCS, .5” Length](https://www.mcmaster.com/92196A070/) | 4 | Midframe |
| [#0 Washer](https://www.mcmaster.com/90107A001/) | 4 | Midframe |
| [#0-80 Nut](https://www.mcmaster.com/91841A115/) | 4 | Midframe |
| [Plastic for Window, .125" thick](https://www.mcmaster.com/8505K721-8505K111/) | 1 | Window, Cut to 1.625"x4.36" |

# Electronic Parts
Various electronic parts are required for the PCBs and the case. Many of these parts can be substituted for similar parts if the originals are not available.
| Description                | Manufacturer                  | P/N                                                                                                             | Quantity | Location        | P/N             |
|----------------------------|-------------------------------|-----------------------------------------------------------------------------------------------------------------|----------|-----------------|-----------------|
| Capacitor, .1uF, 603 Size  | Samsung Electro-Mechanics     | [CL10B104KB8NNWC](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNWC/3887593) | 3        | PDU             | CL10B104KB8NNWC |
| Capacitor, 1000uF, Radial  | Nichicon                      | [UPW1A102MPD6](https://www.digikey.com/en/products/detail/nichicon/UPW1A102MPD6/589488)                         | 1        | Case            | UPW1A102MPD6    |
| Capacitor, 10uF, 805 Size  | Samsung Electro-Mechanics     | [CL21A106KPFNNNG](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL21A106KPFNNNG/3894419) | 2        | PDU             | CL21A106KPFNNNG |
| Header, 2x6 Pin, Female    | Sullins Connector Solutions   | [PPPC062LFBN-RC](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPPC062LFBN-RC/810246)  | 1        | PDU             | PPPC062LFBN-RC  |
| Header, 2x6 Pin, Male      | Sullins Connector Solutions   | [PEC06DAAN](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PEC06DAAN/860597)            | 1        | Case            | PEC06DAAN       |
| Jumper, 1206 Size          | Stackpole Electronics Inc     | [RMCF1206ZG0R00](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF1206ZG0R00/1756903)   | 1        | PDU             | RMCF1206ZG0R00  |
| Level Translator           | Texas Instruments             | [SN74LVC1T45DCKR](https://www.digikey.com/en/products/detail/texas-instruments/SN74LVC1T45DCKR/639456)          | 3        | PDU             | SN74LVC1T45DCKR |
| Light Pipe                 | Visual Communications Company | [LFC012CTP](https://www.digikey.com/en/products/detail/visual-communications-company-vcc/LFC012CTP/5156886)     | 1        | Case            | LFC012CTP       |
| Power Switch               | E-Switch                      | [EG120](https://www.digikey.com/en/products/detail/e-switch/EG1201/101720)                                      | 1        | Case            | EG120           |
| Resistor, 300Ohm, 603 Size | Stackpole Electronics Inc     | [RMCF0603JT300R](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603JT300R/1712236)   | 1        | PDU             | RMCF0603JT300R  |
| Resistor, 5.1K, Size 603   | Stackpole Electronics Inc     | [RMCF0603FT5K10](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT5K10/1760908)   | 2        | Power Entry PCB | RMCF0603FT5K10  |
| USB Connector              | CUI Devices                   | [UJC-VP-3-SMT-TR](https://www.digikey.com/en/products/detail/cui-devices/UJC-VP-3-SMT-TR/14310511?s=)           | 1        | Power Entry PCB | UJC-VP-3-SMT-TR |