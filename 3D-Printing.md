The case is designed to be 3D printed. It consists of five parts, you will need to print one of each.
| Part | Picture |
| --- | --- |
| Case Front | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/images/Case Front.JPG" height="100"> |
| Case Back | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/images/Case Back.JPG" height="100"> |
| Midframe | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/images/Midframe.JPG" height="100"> |
| Neopixel Holder | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/images/Neopixel Holder.JPG" height="100"> |
| Battery Cover | <img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/images/Battery Cover.JPG" height="100"> |

Files to print are located [here](https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/STL%20Files.zip), or uploaded to [Thingiverse](https://www.thingiverse.com/thing:5222573).

Print settings largely don't matter. I printed these parts in PLA at .2mm layer height. Print orientation should be as shown below.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/images/Build Plate Layout.JPG" height="300">

However, it is important to note that the front and midframe parts both have embedded nuts. The print should not use support, and the print will need to be paused at three points to install the nuts.

The first pause will be at 3.38mm off the build plate to install nuts into the midframe. You will need to install two #2-56 nuts (red boxes), and three M2.5 nuts (green boxes).

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/images/Midframe-nut-install-labeled.JPG" height="300">


The second pause is at 8.57mm off the build plate to install four #0-80 nuts in the front case.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/images/Case-front-nut-install-pic.JPG" height="300">


The final pause is at 31.75mm off the build plate to install four #4-40 nuts.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/images/Case-front-nut-install-2.JPG" height="300">

The method of implementing this pause will vary based on your slicing software. I use simplify 3D. To implement a pause in Simplify 3D:

First, use the preview feature to determine the layer at which we need to pause. Note that you want to pause *before* the top layer is placed on the hex cavities. Find the first layer that puts material above the hex cavity, and go one layer before that. Once you have the layer numbers, edit the process settings, go to the 'Scripts' tab, and add the following to the 'Post Processing' section.

`{REPLACE "\n; layer <REPLACE WITH YOUR LAYER NUMBER>," "\n;***PAUSE***\nM83\nG1 E-1.0 F6000\nG91\nG1 Z5.0\nG90\nG1 X10 Y280 F6000\nM84 E0\nM0\nM82\nG92 E0\n;layer <REPLACE WITH YOUR LAYER NUMBER>,"}`

in the image below, I am pausing at layer 87 and 319.

<img src="https://github.com/ilikecake/Wall-Clock-V2/blob/main/Case/images/Simplify3D-settings-labeled.JPG" height="300">

That command will pause the print, move the print head up a bit, and to the back-left of the print bed out of the way. Note that it also retracts a few mm of filament. You will want to manually push the filament back to the nozzle before resuming the print.

If you want the details of what that command does you can look up what the G-codes do [here](https://marlinfw.org/meta/gcode/).
