> [!NOTE]
> This page is still under revision and not yet complete.<br/>Also note that I have some experience with ESP's, but not much with ESPHome. If you find something in this description that can be made easier - let me know, thanks! :)

When this project started back in 2014, I used an RS485-to-USB stick connected to a Raspberry Pi running the `smarthome.py` home automation system (later renamed to `SmartHomeNG`). Some time later, I changed the hardware connection to USR IOT (and later also WaveShare) serial-to-Ethernet adapters. Initially, these were connected using a virtual serial port created with `socat`; later, I switched to a direct socket connection to the adapter itself.

In parallel, I started experimenting with ESP-based projects in early 2018. Most of them were running ESPEasy firmware, and some still are today. A simple REST API made sure that the ESPs could be controlled by basically any modern home automation system.

I've always planned to bring both worlds together - partly just for the tinkering, as my professional background is in electronics, but also because I wanted full control over the firmware of the RS485 ser2net adapter. The commonly-used adapters such as those from USR IOT, WaveShare or Elfin rarely receive firmware updates, so projects are more or less limited by the quality and functionality provided by the manufacturer's firmware 'as is'.

However, a typical ESP-based RS485 project running on bus power (see e.g. one of my earlier tests [here](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/wiki/Appendix-1-%E2%80%90-Tested-adaptors#%EF%B8%8F-esp-based-converters)) requires at least three separate boards to be soldered together: the ESP itself, a step-down converter for 24V bus power to the ESP's 5V/3.3V, and a RS485-to-UART interface board (as the voltages differ here, too). On top of that, a custom casing usually needs to be designed and produced for the whole setup of the 3 boards. While perfectly fine for a tinkering project, this isn't exactly a convenient or suitable solution for most users of my integrations.

That situation changed recently thanks to a rather random Internet find.

## Requirements and the solution

My key requirements for an ESP-based Helios/Vallox hardware solution are:

* easy wiring to the RS485 bus (terminals with screws or push-wire),
* no soldering - ideally an 'all-in-one' board,
* powered directly from the +24V of the Helios/Vallox bus,
* small and easy to handle,
* ready-made casing / housing,
* easy to set up in the home automation system,
* firmware should remain under the end user's control,
* ideally Plug & Play (or close to it).

The [Elecram RS485 Bridge – ESP32-C6 WiFi/Zigbee](https://elecram.com/products/esp32-c6-wifi-zigbee-to-rs485-bridge) was the first device I found that met all of these requirements. That doesn't mean there aren't any others - I may simply not have come across them yet.

Revision 2 of the board worked with my ventilation unit almost out of the box - all I had to do was remove a small jumper to disable the onboard bus termination. Thanks to HA's recent move to `serialx`, it can also be adopted with just a few clicks in Home Assistant.

I was pleasantly surprised by how easy the whole setup turned out to be, even when starting with the stock firmware and its default settings.

<a href="images/elecram/elecram_1.png"><img width="49%" alt="Elecram RS485 Bridge" src="images/elecram/elecram_1.png" /></a>&nbsp;
<a href="images/elecram/elecram_2.png"><img width="49%" alt="Elecram RS485 Bridge" src="images/elecram/elecram_2.png" /></a><br/><br/>
<p align="center">
  <a href="images/elecram/comparing_sizes.png"><img width="49%" alt="Elecram RS485 Bridge" src="images/elecram/comparing_sizes.png" /></a>
  <br/><sup>Just need to spray-paint it in high-gloss white. ;)</sup>
</p>

## Benchmarks

The following numbers are average durations measured over ~24 hours for a single poll of all registers. The integration performs such a poll every 60 seconds:

- Helios/Vallox integration before v2026.10, direct _socket_ connection (`HA → socket → 1 Gbit LAN → USR DR-134 → RS485`): **~0.81 s**
- Helios/Vallox integration v2026.10+, using _serialx socket_ (`HA → serialx → socket → 1 Gbit LAN → USR DR-134 → RS485`): **~0.84 s**
- Helios/Vallox integration v2026.10+, using _serialx with ESPHome_ (`HA → serialx → ESPHome API → WiFi → ESP → UART → RS485`): **~1.34 s**

So, compared to the wired LAN/USR setup we started with, the ESPHome-based WiFi connection adds roughly 0.5 s to a complete poll - absolutely acceptable, at least to me.

## Setup procedure 1 (default, using stock firmware)

* Use a USB-C cable to connect the board to your PC and power it up.

* **Step A: Connect the board to your WiFi (this makes sure we can use WiFi later)**

  * Open the WiFi settings on your smartphone.

  * The board offers an access point called `Elecram-ESP32-C6...` - connect to it.

  * In your phone's browser, open `192.168.4.1`.

  * Tap the name of your WiFi network and enter the password.

  * Do not forget to save - done.<br/>
      <a href="images/elecram/wifi_setup_1.png"><img height="300px" alt="Elecram RS485 Bridge" src="images/elecram/wifi_setup_1.png" /></a>     <a href="images/elecram/wifi_setup_2.png"><img height="300px" alt="Elecram RS485 Bridge" src="images/elecram/wifi_setup_2.png" /></a>

  * **How to check:** The Elecram device should now be visible in your router with a DHCP-assigned IP address.<br/>Note: HA uses auto-discovery to identify devices, so IP addresses changed later by DHCP shouldn't be an issue here.

* **Step B: Add the board to Home Assistant**

  * Keep the device connected through USB.

  * Open Home Assistant in your browser.

  * Go to `Settings > Devices & Services` - HA should automatically offer to adopt the device.<br/>_Note: In one of my tests I had to restart HA for the ESP to show up for adoption._

  * Click `Add` - done.<br/>
      <a href="images/elecram/adopt_1.png"><img width="80%" alt="Elecram RS485 Bridge" src="images/elecram/adopt_1.png" /></a>

  * **How to check:** The Elecram device should now be visible under `Settings > Connectivity > Serial`.<br/>
      <a href="images/elecram/check_adopt_1.png"><img width="40%" alt="Elecram RS485 Bridge" src="images/elecram/check_adopt_1.png" /></a><a href="images/elecram/check_adopt_2.png"><img width="40%" alt="Elecram RS485 Bridge" src="images/elecram/check_adopt_2.png" /></a>

That's it - the basic setup is complete. Proceed to [Commissioning / wiring](#commissioning--wiring) below.

## Alternatively: Setup procedure 2 (advanced, using your own `config.yaml` in ESPHome)

-
-
-

## Commissioning / wiring

> [!WARNING]
> **Pull the ventilation unit's power plug before starting!**  
> Even a brief accidental contact between +24V and A/B/GND _**WILL**_ cause unrepairable damage to the RS485 bus electronics of your ventilation!

The wiring can be completed in less than 10 minutes:

- Remove the small jumper from the board. There is only one, located roughly at the bottom center of the PCB. You will need a Torx screwdriver to open the casing. If you forget to remove the jumper, there will be an additional 120 Ohms termination resistor added to the bus, which drops the impedance from ~230 Ohms down to ~80 Ohms. This will result in a lot of read / write errors, or the PCB may even not function at all.<br/>
  <a href="images/elecram/elecram_3.png">
    <img align="center" width="95%" alt="Elecram RS485 Bridge" src="images/elecram/elecram_3.png" />
  </a>

- Connect the four wires as shown in the picture. Standard jumper wires, as commonly used with breadboards, worked fine for me, but other suitable 4 wires should work as well - for example, a cut RJ45 Ethernet cable. Note: GND and V<sub>CC-</sub> are connected within the ventilation, so instead of the usual 5 wires, we only need 4 here (we do not need 'M').<br/>
  <a href="images/elecram/wiring.png">
    <img align="center" width="95%" alt="Elecram RS485 Bridge" src="images/elecram/wiring.png" />
  </a>

- You can make the connection either inside the electrical junction box, which is usually located close to the ventilation unit (the casing hides nicely inside that box), _OR_ directly at the remote control, as shown in above picture. Check the [general wiring guide](./Wiring-how‐to#selecting-the-best-access-method) if you a re not sure where to place the wires.

- I strongly recommend taking a photo of the existing wiring before you start. This makes it much easier to identify which wire color belongs to which terminal in case a wire is accidentally pulled out. Especially the default wiring inside the junction box pretty often looks quite messy (not your fault, I know).