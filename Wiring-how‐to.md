## Precauations

If you are not an electrical or electronics engineer or do not have practical experience in this field, please consult someone who is qualified to perform the wiring for you.

Why?

Connecting the 24V internal supply to the wrong terminal is not a matter of trial and error. Incorrect wiring or accidental contact between +24V and the bus ports WILL damage the electronics of your ventilation system. Always disconnect the device from mains power before starting any wiring or connections - **make sure you pull the plug!**

This is not a joke - I am aware of at least two cases where even a very brief contact between the +24V power line and an RS485 data/bus cable caused irreparable damage to the bus controllers, both on the main remote and the mainboard.
<br/><br/>
Proceed at your own risk!
<br/><br/><br/>

## Selecting the best access method

**IMPORTANT! Disconnect mains power and unplug the device before proceeding!**

Below again the schematic of the entire system:
<br/><br/>
![schema](https://github.com/user-attachments/assets/47c5daa0-8d7b-492a-b1d5-ee2267f927b0)
<br/><br/>
There are two easy ways to access the RS485 bus: The connection box, which is typically located near the ventilation unit (this is my preferred method).
And the remote control unit.
<br/><br/>
![klemmkasten-500px](https://github.com/user-attachments/assets/d36a2e27-7c5b-4433-bd90-24337168c86d)  ![fb_500px](https://github.com/user-attachments/assets/22ee5324-0286-4af4-a776-6c1be7ee9764)
<br/><br/>
Wiring terminal schematics:
<br/><br/>
![klemmkasten_vallox_500px](https://github.com/user-attachments/assets/530eaf0d-3814-4919-8865-91f95984abd7)   ![remote_500px](https://github.com/user-attachments/assets/dbe3b267-4ce9-4381-881e-aa51ccd6da91)
<br/><br/><br/>
Doing the Actual Wiring
At a minimum, you need to connect:
- A+ of the RS485 bus → A+ data port of your LAN/WiFi adapter.
- B- of the RS485 bus → B- data port of your LAN/WiFi adapter.

Optional Connections:
- M (Ground/GND) → Can optionally be connected to the shield or a separate wire.
- + (24V power supply for remotes) → Can be used if your LAN/WiFi adapter supports it (either directly or via a DC/DC step-down converter). In this case, no external power supply is needed.
- - (Second line of the 24V power supply) → Usually connects to "GND" or "-" on the power input.

I have successfully run an adapter 100% stable for over 10 years using just two spare 20 cm, 1.5 mm² NYM wires, without shielding, termination, or any additional connections. So, the last three connections are truly optional.