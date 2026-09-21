Over the years, I have tested various LAN adapters. Below is a list of those that I successfully configured, along with their setup options. All of them have been tested to work reliably in both serial mode and socket mode.

## ❗ Warning: USR DR-164 ❗

There are several reports on this specific adaptor. So far, nobody got it working, for unknown reasons. I'm a big fan of the 'USR Lipstick' models (and have a wired one running myself on my production system), but this specific Wifi model seems odd. Stay away. If Wifi is a must-have: Go for the Elfin EW11A instead.

## ✅ USR TCP232-304

[![Generic badge](https://img.shields.io/badge/External_power_supply-Yes-green.svg)](https://shields.io/)
[![Generic badge](https://img.shields.io/badge/Runs_on_bus_power-No-red.svg)](https://shields.io/)
[![Generic badge](https://img.shields.io/badge/Native_RS485-Yes-green.svg)](https://shields.io/)
<sup>&nbsp;&nbsp;&nbsp;&nbsp;[(->Manufacturer link)](https://www.pusr.com/products/1-port-rs485-to-ethernet-converters-usr-tcp232-304.html)</sup>

This was my very first ser2net adapter after I moved away from USB connections, and it operated reliably 24/7 from ~2017 until 2024. To my best of my knowledge, it is no longer available for purchase, but maybe you can get a cheap used one. The manufacturer’s website also lists [various newer modules](https://www.pusr.com/products/serial-to-ethernet-converters.html), including WiFi-enabled models. When choosing a replacement, make sure to select an RS485 model, NOT a RS232 one, as RS232 converters are incompatible. (Yes, the name "TCP232-304" is misleading; despite the name, this is indeed an RS485 converter, not RS232.)

All of those converters need a separate 5V DC power supply (I did not test if a step-down converter from the 24V of the ventilation would supply sufficient current).

![image](https://github.com/user-attachments/assets/5805c24d-08e5-480f-9474-7ef28affb5c9)

Most important options are the IP settings, the communication settings (9600 8N1), the work mode 'TCP Server' as well as the local port to connect to:

![image](https://github.com/user-attachments/assets/e836d0f5-b1b2-46b3-bcb1-eddd9741104d)
![image](https://github.com/user-attachments/assets/4f5b88d7-aa7d-4c47-ab5a-5a9874d39dbd)
![image](https://github.com/user-attachments/assets/b1419424-9972-46db-827d-646a53e3988f)
![image](https://github.com/user-attachments/assets/66b8925e-b8e4-4b30-bd04-4f239eca4472)
![image](https://github.com/user-attachments/assets/852290d4-d84c-4429-b006-e99542dcc18a)

## ✅ Waveshare RS485 TO ETH

[![Generic badge](https://img.shields.io/badge/External_power_supply-Yes-green.svg)](https://shields.io/)
[![Generic badge](https://img.shields.io/badge/Runs_on_bus_power-Yes-green.svg)](https://shields.io/)
[![Generic badge](https://img.shields.io/badge/Native_RS485-Yes-green.svg)](https://shields.io/)
<sup>&nbsp;&nbsp;&nbsp;&nbsp;[(->Manufacturer link)](https://www.waveshare.com/wiki/RS485_TO_POE_ETH_(B))</sup>

The Waveshare RS485 TO POE ETH (B) was the first converter I connected directly to the 24V power supply of the ventilation system, eliminating the need for an additional power supply. It is also PoE-capable, offering great flexibility for power options. This module is designed for top-hat rail mounting, providing a cleaner and more secure installation compared to "free-floating" (=non-mounted) converters.

There appears to be a WiFi-capable "sister" module called [RS485 TO WIFI/ETH](https://www.waveshare.com/wiki/RS485_TO_WIFI/ETH) (which I have not tested). 

![image](https://github.com/user-attachments/assets/5fdee21c-3310-426d-9861-6c44084fb8c6)

This converter has all configuration options on a single page:

![image](https://github.com/user-attachments/assets/c7bb75c6-4b39-41d2-b36d-3d8fbfad7efe)

## ✅ USR DR-134 "Lipstick"

[![Generic badge](https://img.shields.io/badge/External_power_supply-Yes-green.svg)](https://shields.io/)
[![Generic badge](https://img.shields.io/badge/Runs_on_bus_power-Yes-green.svg)](https://shields.io/)
[![Generic badge](https://img.shields.io/badge/Native_RS485-Yes-green.svg)](https://shields.io/)
<sup>&nbsp;&nbsp;&nbsp;&nbsp;[(->Manufacturer link)](https://www.pusr.com/products/Lipstick-Size-Serial-Device-Server.html)</sup>

This is the converter I am currently using.

It is extremely compact and features a top-hat rail mounting design. The cable terminals are well-suited for 1.5 mm² cables (e.g., standard NYM). The power supply ranges from 5–24V DC, allowing the use of the 24V DC bus supply from the ventilation system.

There also appears to be a [Wifi 'sister' module DR164](https://www.pusr.com/products/Serial-to-Dual-Band-WiFi-Converter.html), which I have not tested (CHECK WARNING ABOVE - several reports it doesn't work!!!).

Be cautious when selecting a model — the RS232 and RS485 versions have different numbers. For RS485, you’ll need the USR-DR1x**4** models (watch out for number four at the end).

![image](https://github.com/user-attachments/assets/81668c1a-6351-4d44-a7df-0828e0a08a38)

The configuration is similar to the other USR model that I have in use since many years (see above). But the whole device -including the web interface- appears way more performant:

![image](https://github.com/user-attachments/assets/b2a8f199-5341-4edf-9195-a4b2cbda424e)
![image](https://github.com/user-attachments/assets/f9fa6ab2-c49d-441d-8f43-d7edc3b4e282)
![image](https://github.com/user-attachments/assets/b275d644-95a4-4925-8ec9-6a0f65ce0ed1)
![image](https://github.com/user-attachments/assets/a960cf31-f1c8-4ccc-b163-4b46e82756e0)
![image](https://github.com/user-attachments/assets/a0d649d3-009b-43c5-9451-c67478fee09b)
![image](https://github.com/user-attachments/assets/b42c5b11-1cd9-4908-b386-75dde946d90f)

## ✅ Elfin EW11A

[![Generic badge](https://img.shields.io/badge/External_power_supply-Yes-green.svg)](https://shields.io/)
[![Generic badge](https://img.shields.io/badge/Runs_on_bus_power-Yes-green.svg)](https://shields.io/)
[![Generic badge](https://img.shields.io/badge/Native_RS485-Yes-green.svg)](https://shields.io/)
<sup>&nbsp;&nbsp;&nbsp;&nbsp;[(->Manufacturer link)](http://www.hi-flying.com/elfin-ew10-elfin-ew11)</sup>

I didn't test this one myself, so I cannot provide screenshots on it's configuration. But several users have reported it is working out-of-the-box (sometimes with a bit of jitter on the bus, which the integration filters out anyways, so no big deal). For the time being, this adaptor seems to be your best option if you are opting for Wifi.

~~Important: I didn't get any reports yet whether the adaptor can be bus-powered or not. Official maker specifications indicate that it is approved to run on 5...18V only, but some reports at least indicate that it also runs on the 24V bus power.~~

> [!IMPORTANT]
> _**Before ordering your adaptor**_ -and if you are planning to run it on bus power- please make sure to read the comment of @honkasalo on the two different models with different voltages (see [discussion #38](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/discussions/38)). Thanks for reporting, honkasalo!

## ⚠️ ESP-based converters

[![Generic badge](https://img.shields.io/badge/External_power_supply-Yes-green.svg)](https://shields.io/)
[![Generic badge](https://img.shields.io/badge/Runs_on_bus_power-No_(needs_24V→5V_conversion_board)-red.svg)](https://shields.io/)
[![Generic badge](https://img.shields.io/badge/Native_RS485-No_(needs_RS485→TTL_conversion_board)-red.svg)](https://shields.io/)

During the migration to Home Assistant, I explored also other options and discovered several ESP-based projects.

Unfortunately, none of them worked reliably enough for me, and all had only a limited set of registers / coils. Some even switched off the ventilation at unforeseeable times when a second device (like one of the above converters) was connected to the bus in parallel. However, it seems feasible to get the ventilation system online with an ESP, provided you find (or make yourself) a stable software implementation for it. Best bet to make it work with this integration would be one of those LAN/RS485 serial bridge firmwares that are specifically made for ESP's.

For testing, I used an ESP Nano C3 powered by the 24V supply of the ventilation system. Important: While most ESP GPIO pins are reportedly 5V tolerant, the standard operating voltage is 3.3V. Therefore, you should NOT connect the ESP directly to the RS485 bus, nor to bus power. Instead, use:

- A step-down converter for 24V → 5V to power the ESP.
- A converter RS485 → TTL (=3V3) for the A+B signal lines.<br/>
  _Side note: To limit number of boards used, it is suggested to power this converter via the ESP's 3V3 output._

Alternatively, you can of course use an external 5V power supply, as I did in this working test setup:

![image](https://github.com/user-attachments/assets/03e7f033-76f8-4344-bdca-6cb1c5830ee4)

However, my preference is for a wired connection. Since I could not find a stable ESP-based integration that met my needs, I chose to stick with my own implementation using the adapters listed above.

> [!NOTE]
> We had recently the first ESP-based implementation of a Vallox device by using ESPHome and a virtual bridge firmware (ser2net; see [discussion #31](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/discussions/31#discussioncomment-15822330) - thanks for proving the concept @chbeerHH, much appreciated!).<br/>Also, as of HA version 2026.05, the HA Core has moved from pyserial to serialx, which will natively support those ser2net bridging features both in HA and ESPHome.<br/>This will be my next hardware project, based on a [Waveshare C6 w/ Display](https://www.waveshare.com/esp32-c6-lcd-1.47.htm), that will even be showing bus activity by using a wheel on the display. I'll update these docs as soon as I can come up with the final implementation.