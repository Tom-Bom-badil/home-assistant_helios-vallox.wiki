_RS-485_ (also called TIA-/EIA-485) is an industry standard that defines the **ELECTRCAL SPECIFICATION** of a 2-wire bus system for serial communication. Due to its design, it is very robust and flexible, which makes it a good choice in industrial environments. The length of a standard cabling is up to 1.200 meters (~3,500 ft) with a data rate of up to 10 MBit/s on short distance (the longer the cabling, the lower the data transmission rate).

Here a schematic of a typical RS485 2-wire installation:
<br/><br/><br/>
![stufe1_500px_1](https://github.com/user-attachments/assets/e0f11b85-1e86-4667-bd89-b51251dcd4dd)<br/><br/>
<br/>
On the bus, each device can communicate by putting voltages on the A and B wires. Here we are sending '01000110' - this can be be the number _70_, or the letter 'F', or something completely different (it is the duty of the protocol to interpret what is communicated here; RS-485 just makes sure that all bus mebers are able to communicate electrically):
<br/><br/><br/>
![Unbenannt-2](https://github.com/user-attachments/assets/8a5e70c5-a468-4ef3-a2b5-2ed1bbb59557)<br/><br/>
As you can see - this is a pretty straightforward and simple setup; just 2 wires needed to connect all members of the bus. On the downside, there are no signalling lines for 'I want to speak!', so each sender has to listen carefully to the bus if there is a free sending slot available before submitting data (=aka 'listening to bus for silence'). Otherwise, data packets may collide and even mix - the reason why the higher-level protocols usually implement checksums and re-sends.

Here are some more details / specs on how RS485 is implemented on Helios / Vallox ventilations:

- They are using a fixed data transmission rate of 9.600 bits per second with 1 start bit, 1 stop bit and no parity (tech-speak: 9600baud 8N1). So, each byte of 8 bits (e.g. a character, a number) takes: 1 start bit + 8 data bits + 1 stop bit = 10 bits to be submitted.<br/><br/>In theory, this makes 9.600 baud by 10 bits  = 960 bytes per second; which is almost 1000 Bytes/s or 1 Byte/ms (rule of thumb for modems in the mid-80's). In a practical environment, it is way less, as we have protocol overhead, re-submissions in case of collisions or faulty packages, and much more.<br/><br/>
- RS485 also specifies a resistor ("terminator") of 120...160 ohms to be placed at each end of the wiring. This makes sure that there are no loose ends, which are a typical 'Welcome!' for interfering and disturbing signals. For this specific implementation, you can ignore this; there are built-in termination resistors both in the mainboard as well as in the remote control.<br/><br/>
- Also against interfering and disturbing signals, the cables used often have a shield. In addition, the shield connects Ground to Ground (GND) on all devices. As per my experience, this is not needed here.<br/><br/>
- And lastly: There are two more wires offered. The voltage between those two wires is constant +24V DC, which is used to supply the remotes with power. You could utilize these two wires for power supply of your RS485-LAN/Wifi adaptor (I currently do this with the USR Lipstick, which can take the +24V directly - for +5V or such would would need an additional step-down converter).<br/><br/>**IMPORTANT! Be careful when dealing with the 24V power supply wires: Connecting it to the low-voltage A / B bus wires _WILL →INSTANTLY← BURN_ your bus electronics!** (I am personally aware of 2 cases where this happened - always unplug the ventilation from power before starting to work, and always double-check cabling before powering on again). Pull the plug!
<br/><br/>
> **tl;dr summary:** A and B to be connected 1:1. Shield / terminators are not required. 2 optional lines offer +24V power supply. Pull plug before working on the cabling.

<br/><br/>
![3](https://github.com/user-attachments/assets/ec7bb923-237b-4275-b461-09836f952395)<br/><br/>