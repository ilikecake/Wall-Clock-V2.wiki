You can perform the below steps after the device is assembled, or before assembly to test everything. I recommend plugging everything together and testing the software before doing the final assembly of the device.

1. Clone repo <add steps on how to do this...>
2. Change the 'wall_clock-TEMPLATE.ini' file to provide the info for your MQTT server. Save the file as 'wall_clock.ini'
3. Open 'wallclock.service' and check
   - Check the line `WorkingDirectory=`. Make sure the path is the full path to the folder with the .py script and .ini file.
   - Check the line `ExecStart=`. Make sure this line correctly points to the python3 executable and has the correct location of the wall_clock.py file.
4. Copy 'wallclock.service' to `/lib/systemd/system/`. You may (will probably) need root privleges for this.
5. Ensure that 'wall_clock.py' is executable: `chmod +x /home/pi/software/wall_clock.py`
6. Set permissions for the 'wallclock.service' file: `sudo chmod 644 /lib/systemd/system/wallclock.service`
7. Restart systemd: `sudo systemctl daemon-reload`
8. Enable the service:
   - To turn on the service now: `sudo systemctl start wallclock.service`
   - To enable the service to start on boot: `sudo systemctl enable wallclock.service`
   
   You can use the start command to test the function of the device. When you are happy with it, use the enable command to make the service start on boot.