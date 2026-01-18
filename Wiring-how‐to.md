## Precauations

If you are not an electrical or electronics engineer or do not have practical experience in this field, please consult someone who is qualified to perform the wiring for you.

Why?

Connecting the 24V internal supply to the wrong terminal is not a matter of trial and error. Incorrect wiring or accidental contact between +24V and the bus ports _**WILL INSTANTLY DAMAGE**_ the electronics of your ventilation system. Always disconnect the device from mains power before starting any wiring or connections - **make sure you pull the plug!**

This is not a joke - I am aware of at least two cases where even a very brief contact between the +24V power line and an RS485 data/bus cable caused irreparable damage to the bus controllers, both on the main remote and the mainboard.
<br/><br/>
Proceed at your own risk!
<br/><br/>
## Selecting the best access method

**IMPORTANT! Disconnect mains power and unplug the device before proceeding!**

Below again the schematic of the entire system:
<br/><br/>
![image](https://github.com/user-attachments/assets/2defabf8-09bf-43bf-9661-a66df0a121cd)
<br/><br/>
There are two easy ways to access the RS485 bus: The connection box, which is typically located near the ventilation unit (this is my preferred method).
And the remote control unit.
<br/><br/>
![image](https://github.com/user-attachments/assets/a8a633cd-eab4-4ecf-9a1e-370c8e4b5ae8)  ![image](https://github.com/user-attachments/assets/b4db6be9-2c01-4797-aadc-9c0eb1d1f2e1)
<br/><br/>
Wiring terminal schematics:
<br/><br/>
![image](https://github.com/user-attachments/assets/80361bdd-1e21-49d8-aec8-f275e35bdbf2)   ![image](https://github.com/user-attachments/assets/370d0506-b919-4482-8d38-6777442f6cd9)<br/><br/><br/>
## Doing the actual wiring
At a minimum, you need to connect:
- A+ of the RS485 bus → A+ data port of your LAN/WiFi adapter.
- B- of the RS485 bus → B- data port of your LAN/WiFi adapter.

Optional Connections:
- `M` (Ground/GND/Shield) → Can optionally be connected to the wire shield or a separate wire.
- `+` and `-` → 24V power supply for remotes. Useful if your LAN/WiFi adapter supports it (either directly or via a DC/DC step-down converter). No external power supply would be needed. The '-' may correspond to 'GND' of the adapters power supply terminal, check the docs for that. !!! Please do not mix it up with GND of the bus. !!!

Hint: I successfully ran an adapter 100% stable for over 10 years using just a spare 20 cm _**NYM 5x 1.5 mm²**_ cable (=standard electrical cabling as it is residing in your walls) - no shield, termination, or any additional connections. On short distance, you really do not need special cables here.