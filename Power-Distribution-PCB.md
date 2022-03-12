The Power Distribution (PDU) PCB provides an interface between the Raspberry Pi and the various sensors and power supply of the clock. It handles level translation and filtering so that the signals are at the right levels and the power supply remains stable. The PDU has connectors for the power entry and the I2C outputs. The neopixel and large capacitor are soldered directly to the board. The PCB has a female connector that attaches to the Raspberry Pi GPIO header.
<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/PCBs/PDU/PDU_PCB_location.jpg" height="300">

## Schematic:

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/PCBs/PDU/PDU V2 Schematic.JPG" height="500">

## Bill of materials
| Name | Value | Size | Manufacturer | Part Number | Section |
| --- | --- | --- | --- | --- | --- |
| IC1 | - | SOT-23-6 | Texas Instruments |  [TXB0101DBVT](https://www.digikey.com/en/products/detail/texas-instruments/TXB0101DBVT/1910143) | Neopixel | 
| C1 | .1uF | 603 | Samsung Electro-Mechanics |  [CL10B104KB8NNWC](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNWC/3887593) | Neopixel | 
| C4 | .1uF | 603 | Samsung Electro-Mechanics |  [CL10B104KB8NNWC](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNWC/3887593) | Neopixel | 
| R3 | 100K | 603 | Stackpole Electronics Inc |  [RMCF0603FT100K](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT100K/1761112) | Neopixel | 
| R1 | 300R | 603 | Stackpole Electronics Inc |  [RMCF0603JT300R](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603JT300R/1712236) | Neopixel | 
| J2 | DNP | DNP | DNP |  DNP | Neopixel | 
| J1 | 4-PIN | JST-PH | Sparkfun |  [PRT-09916](https://www.sparkfun.com/products/9916) | Power In | 
| R6 | PTC | 1206 | Bel Fuse Inc. |  [  0ZCJ0050FF2G](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF1206ZT0R00/1942835) | Power In | 
| J3 | DNP | DNP | DNP |  DNP | Power In | 
| C2 | 10uF | 805 | Samsung Electro-Mechanics |  [CL21A106KPFNNNG](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL21A106KPFNNNG/3894419) | Power In | 
| C3 | .1uF | 603 | Samsung Electro-Mechanics |  [CL10B104KB8NNWC](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNWC/3887593) | Power In | 
| R1 | 100R | 603 | Stackpole Electronics Inc |  [RMCF0603FT100R](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT100R/1761113) | Power In | 
| R2 | 100R | 603 | Stackpole Electronics Inc |  [RMCF0603FT100R](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT100R/1761113) | Power In | 
| R5 | 10K | 603 | Stackpole Electronics Inc |  [RMCF0603FT10K0](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT10K0/1761235) | Power In | 
| R4 | DNP | 603 | DNP | DNP | Power In | 
| R7 | 10K | 603 | Stackpole Electronics Inc |  [RMCF0603FT10K0](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT10K0/1761235) | Power In | 
| R9 | 10K | 603 | Stackpole Electronics Inc |  [RMCF0603FT10K0](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT10K0/1761235) | Power In | 
| FET1 | N-Channel | SOT-323 | Diodes Incorporated |  [DMN67D8LW-13](https://www.digikey.com/en/products/detail/diodes-incorporated/DMN67D8LW-13/5768507) | Power In | 
| FET2 | N-Channel | SOT-323 | Diodes Incorporated |  [DMN67D8LW-13](https://www.digikey.com/en/products/detail/diodes-incorporated/DMN67D8LW-13/5768507) | Power In | 
| IC2 |  | 8-TSSOP | Analog Devices Inc. |  [LTC4313CMS8-1#PBF](https://www.digikey.com/en/products/detail/analog-devices-inc/LTC4313CMS8-1-PBF/2781131) | I2C Interface | 
| R12 | 10K | 603 | Stackpole Electronics Inc |  [RMCF0603FT10K0](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT10K0/1761235) | I2C Interface | 
| C7 | .1uF | 603 | Samsung Electro-Mechanics |  [CL10B104KB8NNWC](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNWC/3887593) | I2C Interface | 
| J6 | 4-PIN | JST-SH | Adafruit |  [4208](https://www.adafruit.com/product/4208) | I2C Interface | 
| J5 | 4-PIN | JST-SH | Adafruit |  [4208](https://www.adafruit.com/product/4208) | I2C Interface | 
| J4 | Female | 2x6 PIN | Sullins Connector Solutions |  [PPPC062LFBN-RC](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPPC062LFBN-RC/810246) | RPi Interface | 
| R10 | 100R | 603 | Stackpole Electronics Inc |  [RMCF0603FT100R](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT100R/1761113) | RPi Interface | 
| R11 | 100R | 603 | Stackpole Electronics Inc |  [RMCF0603FT100R](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT100R/1761113) | RPi Interface | 
| C6 | 10uF | 805 | Samsung Electro-Mechanics |  [CL21A106KPFNNNG](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL21A106KPFNNNG/3894419) | RPi Interface | 
| C5 | .1uF | 603 | Samsung Electro-Mechanics |  [CL10B104KB8NNWC](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNWC/3887593) | RPi Interface | 



## Board Layout
| Top | Bottom |
| --- | --- |
| <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/PCBs/PDU/PDU V2 Top.JPG" height="300"> | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/PCBs/PDU/PDU V2 Bottom.JPG" height="300"> |

## Notes
* The J4 silkscreen is on the top, but it should be installed on the bottom.
* The previous version of this board had some errors. I also updated the board to use components that are easier to find.

The PCB for this board can be purchased from [OSHPark](https://oshpark.com/shared_projects/3Y6FiWnK) or you can take the [design files](https://github.com/ilikecake/Wall-Clock-V2/blob/main/PCBs/PDU/Wall_Clock_PDU_v21.zip) and find your own way to produce the PCB.
