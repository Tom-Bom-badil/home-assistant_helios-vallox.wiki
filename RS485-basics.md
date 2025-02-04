## Advanced technical background - RS485

Helios / Vallox ventilations are using a data transmission rate of 9.600 bits per second with 1 start bit, 1 stop bit and no parity bit (tech-speak: 9600 baud, 8N1). So, it transfers 1 start bit + 8 data bits + 1 stop bit = 10 bits for each single byte / character / number. In theory, it would be able to transfer 9.600 baud / 10 bits per byte = 960 bytes per second = almost one byte / number / character per millisecond. In a practical environment, it is way less.

This is a schematics of the serial RS485 bus with its 'A' and 'B' data wires:
<br/><br/>
![stufe1_500px](https://github.com/user-attachments/assets/8b9800b1-de6e-4bd2-be4f-dddc4ad8abf2)<br/><br/>
<br/><br/>
On the bus, each device has a unique address, and can communicate with other devices by putting voltages on the A and B wires:
<br/><br/>
![RS485signals_500px](https://github.com/user-attachments/assets/64f97cba-0724-4e14-966b-480f12f557b9)
<br/><br/>
As you can see - this is a pretty simple setup; just 2 wires needed. Typically the maximum length of the cabling is up to 1.200 meters (~3,500 ft) with a maximum of up to 10 MBit/s data rate (short-distance wires only). The longer the cabling, the lower the data transmission rate.

On the downside, there are no signalling lines for 'somebody wants to speak', so each potential sender has to listen carefully if there is a free slot available before sending to the bus (=aka 'listening for bus silence').