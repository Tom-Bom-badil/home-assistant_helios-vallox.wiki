## How does it work?

All Helios/Vallox ventilation systems consist of several components. Some are optional, but there is always at least the ventilation unit itself and one remote control. Compared to the 'regular' modes of the family, the Helios Pro and Vallox SE models are equipped with an RS485 bus for communication between the ventilation unit’s mainboard and other system components, including remote control(s):<br/><br/>

![drawing1](https://github.com/user-attachments/assets/9693e5f4-af6f-41b4-8e0c-09dcbd3e5245)<br/><br/>

The standard RS485 bus supports up to 32 devices connected in parallel. Adding a serial-to-LAN/Wi-Fi adapter enables communication with the bus for monitoring, and for sending commands.

Now we just need a software that "speaks" the proprietary (=non-standardized) protocol used by the ventilation components, and that emulates an additional remote control. This is exactly the functionality provided by this integration.