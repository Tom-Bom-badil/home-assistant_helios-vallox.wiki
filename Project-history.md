## The history of this project

This project began in early 2014 on a Raspberry Pi Model B, which was connected to my Helios EC 300 Pro using a USB RS485 converter. The Raspberry Pi was running a parallel instance of my home automation system, dedicated solely to the ventilation.

After successfully implementing the first Python script, the idea soon arose to remove this parallel instance. Maintaining and synchronizing it with the main installation required considerable effort.

This led to the idea of connecting the ventilation system through a network-based converter, allowing direct control by the central home automation system.

In 2016, this idea was implemented: the USB-to-serial direct connection on the Raspberry Pi was replaced with a LAN-to-serial connection, which tunneled a socat virtual serial port from the home automation system to the ventilation.

With the transition to Home Assistant in 2024, it became evident that implementing socat in HAOS was challenging. As a result, the script was modified to replace serial communication with direct, socket-based communication, rendering socat obsolete.


Referenzen: KNXUF thread, altes Git
