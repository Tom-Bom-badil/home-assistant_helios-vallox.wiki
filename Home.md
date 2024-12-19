Welcome to the home-assistant_helios-vallox wiki! The Wiki is currently under construction.
![rb_2213](https://github.com/user-attachments/assets/712a475f-cf2d-4320-baf2-508a9b64bb32)
If you need more information on how all this works, please go to [this wiki](https://github.com/Tom-Bom-badil/helios/wiki) that I made for the predecessor of this HA Custom Integration. I will transfer and translate the information from there to here step by step, and also include a wiring instruction for the various LAN/Wifi adaptors.

Here a pic of what we are aiming to with this integration:

![image](https://github.com/user-attachments/assets/0628f75e-3c4b-4377-a5bd-18d40fefc75d)


# How does it work?

The Helios / Vallox ventilation systems consist of several components. Some are optional, but there is always at least the ventilation device itself and one remote control:

![drawing1](https://github.com/user-attachments/assets/9693e5f4-af6f-41b4-8e0c-09dcbd3e5245)

The Pro (Helios) and SE (Vallox) models are equipped with a RS485 bus for the communication between the mainboard in the ventilation and other system components, including the remote control(s).

We are using the fact that a RS485 bus can have up to 255 devices, and connect a serial <-> LAN/Wifi adaptor to the bus. Next step is to make a piece of software that behaves like a regular remote control (done by this integration).

And there we go - we can monitor and even control the house ventilation. It's that easy. ;)

# Precauations

If you want to connect your ventilation to HA as shown in this repo, please consider the following:

> If you are not a certified electrical or electronics engineer yourself, please ask a someone who is to do the wiring for you.

Why?

- We are doing the cabling next to pins with main power (110/230 Volts, depending on where you live). Contact to main power *WILL* harm *YOU*.
- Any connection of main power or the 24V internal power supply to the wrong place *WILL* harm your *VENTILATION*. There is no try-and-error here, nor a second attempt.

It is very likely that we can agree that both kinds of incidents should be avoided.

> Also, please make sure that you have pulled the main plug of the ventilation or even better switched off the main power fuse for this circuit before starting with conneting the cables. Thank you.

# What is needed to do this?

You will need:

- a RS485-LAN/Wifi adaptor of your choice (I will include a list of tested adaptors and their setup at a later point),
- a short (20-30cm) cable with at least 2 wires.

No need to be picky on the cable - with the predecessor of this integration I had my adaptor running for 8+ years 24/7 on 2 single NYM 1.5mm² wires, each ~20cm long. No prblems at all.

