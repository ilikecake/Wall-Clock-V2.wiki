The Power Distribution (PDU) PCB provides an interface between the Raspberry Pi and the various sensors and power supply of the clock. It handles level translation and filtering so that the signals are at the right levels and the power supply remains stable. The PDU is intended to have wires soldered between it and the various components of the device. The PCB has a female connector that attaches to the Raspberry Pi GPIO header.
<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/PCBs/PDU/PDU Installed.JPG" height="300">

## Schematic:

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/PCBs/PDU/PDU V1 Schematic.JPG" height="500">

## Bill of materials
| Name | Value | Size | Manufacturer | Part Number |
| --- | --- | --- | --- | --- |
| C1 | .1uF | 603 | Samsung Electro-Mechanics | [CL10B104KB8NNWC](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNWC/3887593) |
| C2 | 10uF | 805 | Samsung Electro-Mechanics | [CL21A106KPFNNNG](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL21A106KPFNNNG/3894419) |
| C3 | .1uF | 603 | Samsung Electro-Mechanics | [CL10B104KB8NNWC](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNWC/3887593) |
| C4 | 10uF | 805 | Samsung Electro-Mechanics | [CL21A106KPFNNNG](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL21A106KPFNNNG/3894419) |
| C5 | .1uF | 603 | Samsung Electro-Mechanics | [CL10B104KB8NNWC](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNWC/3887593) |
| IC1 | - | SC-70-6 | Texas Instruments | [SN74LVC1T45DCKR](https://www.digikey.com/en/products/detail/texas-instruments/SN74LVC1T45DCKR/639456) |
| IC2 | - | SC-70-6 | Texas Instruments | [SN74LVC1T45DCKR](https://www.digikey.com/en/products/detail/texas-instruments/SN74LVC1T45DCKR/639456) |
| IC3 | - | SC-70-6 | Texas Instruments | [SN74LVC1T45DCKR](https://www.digikey.com/en/products/detail/texas-instruments/SN74LVC1T45DCKR/639456) |
| J2 | Female | 2x3 Pin | Sullins Connector Solutions | [PPPC062LFBN-RC](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPPC062LFBN-RC/810246) |
| R1 | 300R | 603 | Stackpole Electronics Inc | [RMCF0603JT300R](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603JT300R/1712236) |
| R2 | 0R | 1206 | Stackpole Electronics Inc | [RMCF1206ZG0R00](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF1206ZG0R00/1756903) |

## Board Layout
| Top | Bottom |
| --- | --- |
| <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/PCBs/PDU/PDU V1 Top.JPG" height="300"> | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/PCBs/PDU/PDU V1 Bottom.JPG" height="300"> |

## Notes
* The J2 silkscreen is on the top, but it should be installed on the bottom.
* Do not populate J1, J3, J4, J5, J6. Wires are soldered in these holes later.

The PCB for this board can be purchased from [OSHPark](https://oshpark.com/shared_projects/3Y6FiWnK) or you can take the [design files](https://github.com/ilikecake/Wall-Clock-V2/blob/bef3dc84244da6093994fe6443a7da23ed26269b/PCBs/PDU/PDU%20V1.zip) and find your own way to produce the PCB.
