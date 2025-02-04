## Precauations

If you are not a electrical or electronics engineer or have no practical experience in this field, please ask someone who is qualified to do the wiring for you. Why?

Connecting the 24V internal supply to the wrong terminal is not a matter of trial and error. Incorrect wiring or accidental contact of +24V to the bus ports *WILL* harm the electronics of your ventilation. Always disconnect the device from main power before starting any wiring or connections. Make sure you pull the plug.

**This is not a joke - I know of at least two cases where a very short contact between +24V power line and a RS485 data / bus cable led to an irrepairable damage of the bus controllers (both in the remote AND on the mainboard).**
<br/><br/>
**Do this at your own risk!**
<br/><br/><br/>

## Selecting the best access method

**IMPORTANT! Disconnect main power / pull the plug!!!**

This is again the schematics of the whole system:
<br/><br/>
![schema](https://github.com/user-attachments/assets/47c5daa0-8d7b-492a-b1d5-ee2267f927b0)
<br/><br/>
There are two possibilities of getting to the RS485 bus easily: The connection box which is usually somewhere close to the ventilation (my preferred way), or the remote control:
<br/><br/>
![klemmkasten-500px](https://github.com/user-attachments/assets/d36a2e27-7c5b-4433-bd90-24337168c86d)  ![fb_500px](https://github.com/user-attachments/assets/22ee5324-0286-4af4-a776-6c1be7ee9764)
<br/><br/>
Schematics of the wiring terminals:
<br/><br/>
![klemmkasten_vallox_500px](https://github.com/user-attachments/assets/530eaf0d-3814-4919-8865-91f95984abd7)   ![remote_500px](https://github.com/user-attachments/assets/dbe3b267-4ce9-4381-881e-aa51ccd6da91)
<br/><br/><br/>
## Doing the actual wiring

At least you will have to connect:
- A+ of the bus to the A+ data port of your LAN/Wifi adaptor,
- B- of the bus to the B- data port of your LAN/Wifi adaptor.

Optional:
- "M" stands for Ground/GND and can optionally go to the shield or a separate wire.
- "+" is the 24V power supply for the remotes - this can be utilized if your LAN/Wifi adaptor supports it (either directly or with a DC/DC step-down converter). In that case, you won't need any external power supply.
- "-" is the second line of the 24V power supply (usually goes into "GND" or "-" power contact).

I had an adapter running 100% stable on 2 spare ~20cm/1.5mm² NYM wires for more than 10 years, without any shield, termination and such, so the latter 3 are really optional.
