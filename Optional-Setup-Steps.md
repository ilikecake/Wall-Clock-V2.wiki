These optional steps disable unused components to conserve power. This device is designed to be powered from a fixed source, so power consumption is not critical. However, minimizing power consumption will allow for more time on the battery backup, and reduce the heat generated inside the case by the hardware.
- Disable HDMI
  - In '/boot/config.txt', change `dtoverlay=vc4-kms-v3d` to `dtoverlay=vc4-fkms-v3d`
  - Run `/usr/bin/tvservice -o` to disable HDMI (-p to re-enable).
  - Add this to the end of `/etc/rc.local` to disable HDMI on boot.
- Turn off bluetooth 
  - In '/boot/config.txt', add `dtoverlay=disable-bt` to disable the hardware.
  - Run `sudo systemctl disable hciuart.service` and `sudo systemctl disable bluetooth.service` to disable the software.

I measure ~150mA power consumption on the 5V line with the above changes. This equates to ~7 hour on-time with a 1200mAh battery. Internal temperature on the CPU is ~95F.