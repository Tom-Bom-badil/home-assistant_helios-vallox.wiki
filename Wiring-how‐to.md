## Precauations

If you are not an electrical or electronics engineer or do not have practical experience in this field, please consult someone who is qualified to perform the wiring for you. Connecting the +24V power supply lines to a bus terminal is not a matter of trial and error. Incorrect wiring or accidental contact between +24V and the bus ports:<br/><br/>_**`!!! WILL INSTANTLY DAMAGE THE CONTROLLERS, WITH UNREPAIRABLE CONSEQUENCES !!!`**_<br/><br/>Always disconnect the device from mains power before starting any wiring or connections - **make sure you pull the plug!**

_**`This is not a joke.`**_ I am aware of at least two cases where a very brief contact between the +24V power and a RS485 data/bus line caused irreparable damage to the bus controllers, both on the remote control and the mainboard. The owners of those devices (one of them a trained electrician, just lazy) had to replace and pay for new ventilation units after. So - proceed at your own risk!

_**`PULL THE PLUG! AND CHECK, CHECK, DOUBLE-CHECK!`**_
<br/><br/>
## Selecting the best access method

Here the schematic of the entire system:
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
To get the bus connecting, you'll need:
- `A` of the RS485 bus → `A+` data port of your LAN/WiFi adapter.
- `B` of the RS485 bus → `B-` data port of your LAN/WiFi adapter.

Optional Connections:
- `M` (Ground/GND/Shield) → Can optionally be connected to the wire shield or a separate wire.
- `+` and `-` → 24V power supply for remotes. Useful if your LAN/WiFi adapter supports it for power supply from the ventilation mainboard (either directly or via a DC/DC step-down converter). The '-' may correspond to 'GND' of the adapters power supply terminal, check the docs for that. !!! Please do not mix it up with GND of the bus. !!!

Hint: I successfully ran an adapter 100% stable for over 10 years using just a spare 20 cm _**NYM 5x 1.5 mm²**_ cable (=standard electrical cabling as it is residing in your walls) - no shield, termination, or any additional connections. On short distance, you really do not need any special cables here.