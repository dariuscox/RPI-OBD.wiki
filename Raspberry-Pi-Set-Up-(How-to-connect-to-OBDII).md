# How to Connect to OBDII on Raspberry Pi 3
1. Open a terminal on the Pi or connect to the Pi via UART or SSH.
2. Type: **sudo bluetoothctl** and press enter.
3. Type: **agent on** and press enter.
4. Type: **default-agent** and press enter.
5. Type: **scan on** and press enter. After this you will see a list of devices, you should see something like **XX:XX:XX:XX:XX:XX OBDII** where **XX:XX:XX:XX:XX:XX** is the mac address for the device.
6. Type: **pair <XX:XX:XX:XX:XX:XX>** (Replace with your OBDII's mac address) and press enter.
7. Type: **trust <XX:XX:XX:XX:XX:XX>** (Replace with your OBDII's mac address) and press enter.
8. Open a new terminal, type: **sudo nano /etc/systemd/system/rfcomm.service** and press enter, once in the file verify or insert these lines and save:
~~~~
	[Unit]
	Description=RFCOMM service
	After=bluetooth.service
	Requires=bluetooth.service
	 
	[Service]
	ExecStart=/usr/bin/rfcomm watch hci0
 
	[Install]
	WantedBy=multi-user.target
~~~~
9. After saving, type: **sudo systemctl enable rfcomm**
10. Type **sudo reboot**, after reboot check the rfcomm status by typing: **systemctl status rfcomm**
11. Type: **sudo vi /etc/rc.local** add this line: `sudo rfcomm bind rfcomm0 <XX:XX:XX:XX:XX:XX>` (Replace with the mac address of your device) and save.
12. Type: **sudo reboot** once more and now the Pi should automatically connect to the OBDII when attempting to access the /dev/rfcomm0 device.

Reference sites:
* [How to Bluetooth on the Raspberry PI](https://www.cnet.com/how-to/how-to-setup-bluetooth-on-a-raspberry-pi-3/)
* [RPI Forum](https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=162911&sid=a66b91e612ca55427712675de82e455b&start=25)
* [RPI to OBDII via Bluetooth](https://medium.com/@fsjohnny/connecting-your-bluetooth-obdii-adapter-or-other-serial-port-adapters-to-a-raspberry-pi-3-f2c9663dae73)