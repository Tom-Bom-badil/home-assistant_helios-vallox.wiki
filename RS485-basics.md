
## Advanced technical background

# In short - how it works I (the hardware part)

This is a schematics of a serial RS485 bus with 'A' and 'B' wires:
<br/><br/>
![stufe1_500px](https://github.com/user-attachments/assets/8b9800b1-de6e-4bd2-be4f-dddc4ad8abf2)<br/><br/>

On the bus, each device has a unique address, and can communicate with other devices by putting voltages on the A and B wires:
<br/><br/>
![RS485signals_500px](https://github.com/user-attachments/assets/64f97cba-0724-4e14-966b-480f12f557b9)

This is a pretty simple setup; just 2 wires needed. Typically the maximum length of the bus is 1.200 meters (~3,500 ft) with up to 10 MBit/s data rate on short distance cabling. The longer the cabling, the lower the data transmission rate.

On the downside, there are no signalling lines for 'somebody wants to speak', so each potential sender has to listen carefully if there is a free slot available before sending to the bus (=aka 'listening for bus silence').

The Helios / Vallox ventilations are using a data transmission rate of 9.600 bits per second with 1 start bit, 1 stop bit and no parity bit (tech-speak: 9600 8N1). So, we we need to transfer 1 start bit + 8 data bits + 1 stop bit = 10 bits for each single byte / character / number. In an ideal environment, we would be able to transfer 9.600 baud / 10 bits per byte = 960 bytes per second - or almost one character per millisecond. In a practical environment, it is way less.

