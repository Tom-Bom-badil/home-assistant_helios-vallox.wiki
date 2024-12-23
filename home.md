This is a Home Assistant (HA) custom integration that enables communication between HA and specific Helios/Vallox ventilation systems via an RS485 interface.

The integration supports bi-directional communication for reading and writing system registers and coils, providing detailed control options.

It builds on the foundation of the SmartHomeNG-Helios plugin ([see here](https://github.com/Tom-Bom-badil/SmartHomeNG-Helios/wiki)), which has been in use since 2014 in my previous home automation setup with a Helios EC 300 Pro ventilation system. Other users have successfully connected the plugin to the following ventilation models:

- Helios: EC 200 Pro R/L, EC 300 Pro R/L, EC 500 Pro R/L
- Vallox: Vallo Plus 510 SE, Vallo Plus 350 SE, Vallox 910 SE, Vallox 090 SE, Vallox Digit SE, Vallox 130D (note: the 130D requires adjustments due to some different register numbers)

The following screenshot demonstrates how the data provided by this integration can be visualized in HA:

![image](https://github.com/user-attachments/assets/0628f75e-3c4b-4377-a5bd-18d40fefc75d)

# How does it work?

All Helios/Vallox ventilation systems consist of several components. Some are optional, but there is always at least the ventilation unit itself and one remote control:

![drawing1](https://github.com/user-attachments/assets/9693e5f4-af6f-41b4-8e0c-09dcbd3e5245)

The Pro (Helios) and SE (Vallox) models are equipped with an RS485 bus for communication between the mainboard of the ventilation unit and other system components, including the remote control(s).

A standard RS485 bus supports up to 32 devices connected in parallel. By adding a serial-to-LAN/WiFi adapter to the bus, we can enable software to act as a regular remote control. All that’s needed is to implement the (proprietary, non-standardized) protocol used by the ventilation components. This functionality is provided by this integration.

# Precauations

If you are not a electrical or electronics engineer or have no practical experience in this field, please ask someone who is qualified to do the wiring for you. Why?

Connecting the 24V internal supply to the wrong terminal is not a matter of trial and error. Incorrect wiring or accidental contact of +24V to the bus ports *WILL* harm the electronics of your ventilation.

>Important: Always disconnect the device from main power before starting any wiring or connections. Make sure you pull the plug.

# What is needed?

You will need:

- A RS485-to-LAN/WiFi adapter of your choice (a list of tested adapters and their setup will be included later),
- a short cable (20–30 cm) with at least two wires (five wires if the converter is power supplied by the bus).

There’s no need to be picky on the cable. In the predecessor of this integration, I successfully ran my adapter 24/7 for over 8 years, using two single NYM 1.5 mm² wires.

# Tested converters

## Introduction

This project began in early 2014 on a Raspberry Pi Model B, which was connected to my Helios EC 300 Pro using a USB RS485 converter. The Raspberry Pi was running a parallel instance of my home automation system, dedicated solely to the ventilation.

After successfully implementing the first Python script, the idea soon arose to remove this parallel instance. Maintaining and synchronizing it with the main installation required considerable effort.

This led to the idea of connecting the ventilation system through a network-based converter, allowing direct control by the central home automation system.

In 2016, this idea was implemented: the USB-to-serial direct connection on the Raspberry Pi was replaced with a LAN-to-serial connection, which tunneled a socat virtual serial port from the home automation system to the ventilation.

With the transition to Home Assistant in 2024, it became evident that implementing socat in HAOS was challenging. As a result, the script was modified to replace serial communication with direct, socket-based communication, rendering socat obsolete.

Over the years, I have tested various LAN adapters. Below is a list of those that I successfully configured, along with their setup options. All of them have been tested to work reliably in both serial mode and socket mode.

## USR TCP232-304

[(->Manufacturer link)](https://www.pusr.com/products/1-port-rs485-to-ethernet-converters-usr-tcp232-304.html)

This was my very first converter, and it operated reliably 24/7 from 2016 to 2024. To the best of my knowledge, it is no longer available for purchase. However, the manufacturer’s website lists [various newer modules](https://www.pusr.com/products/serial-to-ethernet-converters.html), including WiFi-enabled models. When choosing a replacement, make sure to select an RS485 model, NOT an RS232 one, as RS232 converters are incompatible. (Yes, the name "TCP232-304" is misleading; despite the name, this is indeed an RS485 converter, not RS232.)

All of those converters need a separate 5V DC power supply (I did not test if a step-down converter from the 24V of the ventilation would work).

![adapter-pic](https://github.com/user-attachments/assets/9cb3ca70-511a-4e53-99c6-8420cb3ff132)

Most important options are the IP settings, the communication settings (9600 8N1), the work mode 'TCP Server' as well as the local port to connect to:

![page1](https://github.com/user-attachments/assets/aec19194-4314-4f0e-828a-e84939b49a38)
![page2](https://github.com/user-attachments/assets/fdac3715-38b3-4be5-96d9-26511617756a)
![page3](https://github.com/user-attachments/assets/87d42964-2bff-4b09-a8f6-52d45a9cd8f9)
![page4](https://github.com/user-attachments/assets/eef5e4ec-1413-41f4-9b73-05861895c859)
![page5](https://github.com/user-attachments/assets/deedeb25-710d-4c45-a7ea-0fee7f0f77c8)

## Waveshare RS485 TO ETH

[(->Manufacturer link)](https://www.waveshare.com/wiki/RS485_TO_POE_ETH_(B))

The Waveshare RS485 TO POE ETH (B) was the first converter I connected directly to the 24V power supply of the ventilation system, eliminating the need for an additional power supply. It is also PoE-capable, offering great flexibility for power options. This module is designed for top-hat rail mounting, providing a cleaner and more secure installation compared to "free-floating" (=non-mounted) converters.

There appears to be a WiFi-capable "sister" module called [RS485 TO WIFI/ETH](https://www.waveshare.com/wiki/RS485_TO_WIFI/ETH) (which I have not tested). 

![adapter-pic](https://github.com/user-attachments/assets/ca31ee2b-39ba-4528-bd5f-668b0c7ad3c0)

This converter has all configuration options on a single page:

![page1](https://github.com/user-attachments/assets/9628f691-51a3-4d5c-8b9c-1a3e3d0e648c)

## USR "Lipstick"

[(->Manufacturer link)](https://www.pusr.com/products/Lipstick-Size-Serial-Device-Server.html)

This is the converter I am currently using.

It is extremely compact and features a top-hat rail mounting design. The cable terminals are well-suited for 1.5 mm² cables (e.g., standard NYM). The power supply ranges from 5–24V DC, allowing the use of the 24V DC bus supply from the ventilation system.

There also appears to be a [Wifi 'sister' module](https://www.pusr.com/products/Serial-to-Dual-Band-WiFi-Converter.html), which I have not tested.

Be cautious when selecting a model — the RS232 and RS485 versions have different numbers. For RS485, you’ll need the USR-DR1x**4** models (watch out for number four at the end).

![adapter-pic](https://github.com/user-attachments/assets/e0a08627-2d73-476e-b1e0-55695cfb228f)

The configuration is similar to the other USR model that I have in use since many years (see above). But the whole device -including the web interface- appears way more performant:

![page1](https://github.com/user-attachments/assets/3b701d1d-16a0-431d-a3e7-69d7b6358e24)
![page2](https://github.com/user-attachments/assets/456a16d3-efe0-497a-b534-916151e30e3b)
![page3](https://github.com/user-attachments/assets/7795246f-d393-450b-9f64-e6dcac821651)
![page4](https://github.com/user-attachments/assets/e9464390-82cd-453e-b400-5bea8761d186)
![page5](https://github.com/user-attachments/assets/9e085cbc-fa69-4c28-9247-a0ca687692ff)
![page6](https://github.com/user-attachments/assets/9fb0a466-bc9c-414e-b291-09da12ba7cd5)

## ESP-based converters

During the migration to Home Assistant, I explored also other options and discovered several ESP-based projects.

Unfortunately, none of them worked reliably enough for me, and all had only a limited set of registers / coils. Some even switched off the ventilation at unforeseeable times when a second device (like one of the above converters) was connected to the bus in parallel. However, it seems feasible to get the ventilation system online with an ESP, provided you find (or make yourself) a stable software implementation for it.

For testing, I used an ESP Nano C3 powered by the 24V supply of the ventilation system. Important: While most ESP GPIO pins are reportedly 5V tolerant, the standard operating voltage is 3.3V. Therefore, you should NOT connect the ESP directly to the RS485 bus, nor to bus power. Instead, use:

- A step-down converter for 24V → 5V to power the ESP.
- A converter RS485 → TTL (=3V3) for the A+B signal lines. Tjhis converter can be powered via the ESP's 3.3V output.

Alternatively, you can of course use an external 5V power supply, as I did in this working test setup:

![adapter-pic](https://github.com/user-attachments/assets/03e7f033-76f8-4344-bdca-6cb1c5830ee4)

However, my preference is for a wired connection. Since I could not find a stable ESP-based integration that met my needs, I chose to stick with my own implementation using the adapters listed above.
