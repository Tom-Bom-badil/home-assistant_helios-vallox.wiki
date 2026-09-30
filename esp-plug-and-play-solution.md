> [!NOTE]
> This page is still under revision and not yet complete.<br/>Also note that I have some experience with ESP's, but not much with ESPHome. If you find something in this description that can be made easier - let me know, thanks! :)

When this project started back in 2014, I used an RS485-to-USB stick connected to a Raspberry Pi running the `smarthome.py` home automation system (later renamed to `SmartHomeNG`). Some time later, I changed the hardware connection to USR IOT (and later also WaveShare) serial-to-Ethernet adapters. Initially, these were connected using a virtual serial port created with `socat`; later, I switched to a direct socket connection to the adapter itself.

In parallel, I started experimenting with ESP-based projects in early 2018. Most of them were running ESPEasy firmware, and some still are today. A simple REST API made sure that the ESPs could be controlled by basically any modern home automation system.

I've always planned to bring both worlds together - partly just for the tinkering, as my professional background is in electronics, but also because I wanted full control over the firmware of the RS485 ser2net adapter. The commonly-used adapters such as those from USR IOT, WaveShare or Elfin rarely receive firmware updates, so projects are more or less limited by the quality and functionality provided by the manufacturer's firmware 'as is'.

However, a typical ESP-based RS485 project running on bus power (see e.g. one of my earlier tests [here](./Appendix-1-‐-Tested-adaptors) requires at least three separate boards to be soldered together: the ESP itself, a step-down converter for 24V bus power to the ESP's 5V/3.3V, and a RS485-to-UART interface board (as the voltages differ here, too). On top of that, a custom casing usually needs to be designed and produced for the whole setup of the 3 boards. While perfectly fine for a tinkering project, this isn't exactly a convenient or suitable solution for most users of my integrations.

That situation changed recently thanks to a rather random Internet find.

## Requirements and the solution

My key requirements for an ESP-based Helios/Vallox RS485 hardware solution are:

* no soldering - ideally an 'all-in-one' board,
* easy wiring to the bus (terminals with screws or push-wire),
* powered directly from the +24V of the Helios/Vallox,
* small and easy to handle,
* ready-made casing / housing,
* easy to set up in the home automation system,
* firmware should fully remain under my control,
* _**ideally Plug & Play (or at least close to it)**_.

The [Elecram RS485 Bridge – ESP32-C6 WiFi/Zigbee](https://elecram.com/products/esp32-c6-wifi-zigbee-to-rs485-bridge) was the first device I found that met all of these requirements (_that doesn't mean there aren't any others - I may simply not have come across them yet_).

Revision 2 of the board worked with my ventilation unit almost out of the box - all I had to do was remove a small jumper to disable the onboard bus termination. Thanks to HA's recent move to `serialx`, it can also be adopted with just a few clicks in Home Assistant.

I was pleasantly surprised by how easy the whole setup turned out to be, even when starting with the stock firmware and its default settings.

<a href="images/elecram/elecram_1.png"><img width="49%" alt="Elecram RS485 Bridge" src="images/elecram/elecram_1.png" /></a>&nbsp;
<a href="images/elecram/elecram_2.png"><img width="49%" alt="Elecram RS485 Bridge" src="images/elecram/elecram_2.png" /></a><br/><br/>
<p align="center">
  <a href="images/elecram/comparing_sizes.png"><img width="49%" alt="Elecram RS485 Bridge" src="images/elecram/comparing_sizes.png" /></a>
  <br/><sup>Just add white glossy spray paint ... 😎</sup>
</p>

## Benchmarks

The following numbers are average durations measured over ~24 hours for a single poll of all registers.<br/>The integration performs such a poll every 60 seconds:

- Integration before v2026.10, direct _socket_ connection (`HA → socket → 1 Gbit LAN → USR DR-134 → RS485`): **~0.81 s**
- Integration v2026.10+, using _serialx socket_ (`HA → serialx → socket → 1 Gbit LAN → USR DR-134 → RS485`): **~0.84 s**
- Integration v2026.10+, using _serialx with ESPHome_ (`HA → serialx → ESPHome API → WiFi → ESP → UART → RS485`): **~1.34 s**

So, compared to the wired LAN/USR setup we started with, the ESPHome-based WiFi connection adds roughly 0.5 s to a complete poll - absolutely acceptable, at least to me.

**Addendum:** It turned out that just by disabling the ESP debug logs, average poll times went down to **~0.95 s**, so there is hardly any difference between Wifi ESP and the wired 1 GBit LAN connecting through 'socket' directly with the ser2net adapter.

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

* Make sure the `ESPHome Device Builder` app is available - if not, add it through `Settings > Apps`.

* Add the following to your `/config/esphome/secrets.yaml` file:

  ```yaml
  wifi_ssid: 'your Wifi name'              # as stated
  wifi_password: 'your wifi password'      # as stated
  
  elecram_api_key: 'E4J38zZQZ8PCtbB1234567890+2XYMUygqiTc2+NQHT=' # pick any
  # elecram_ota_password: 'password for Wifi-based ESP updates'   # pick any
  
  # if you want to use DHCP, just leave this sectione out:
  elecram_ip: '192.168.178.38'             # fixed ESP IP address
  elecram_gateway: '192.168.178.1'         # your router
  elecram_dns: '192.168.178.5'             # your DNS Server (usually router, too)
  ```

* Use a USB-C cable to connect the board to your PC and power it up.

* In the ESPHome device builder, choose `Add new device`, then `Create new project`.<br/>
    <a href="images/elecram/advanced_01.png"><img width="45%" alt="Elecram RS485 Bridge" src="images/elecram/advanced_01.png" /></a>&nbsp;&nbsp;<a href="images/elecram/advanced_02.png"><img width="45%" alt="Elecram RS485 Bridge" src="images/elecram/advanced_02.png" /></a>

* Choose `esp32-c6-devkitm-1` in the `Select your board` window.<br/>
    <a href="images/elecram/advanced_03.png"><img width="90%" alt="Elecram RS485 Bridge" src="images/elecram/advanced_03.png" /></a>

* Pick the COM Port your system has created when you plugged in the USB (should be something like `USB/JTAG serial debug (COMx)`)<br/>
    <a href="images/elecram/advanced_04.png"><img width="50%" alt="Elecram RS485 Bridge" src="images/elecram/advanced_04.png" /></a>

* Choose `esp32-c6-devkitm-1` in the `Select your board` window.<br/>
    <a href="images/elecram/advanced_05.png"><img width="50%" alt="Elecram RS485 Bridge" src="images/elecram/advanced_05.png" /></a>

* Enter a name for the boad (any; we set it later by using YAML anyways)<br/>
    <a href="images/elecram/advanced_06.png"><img width="50%" alt="Elecram RS485 Bridge" src="images/elecram/advanced_06.png" /></a>

* Basic setup is done:<br/>
    <a href="images/elecram/advanced_07.png"><img width="90%" alt="Elecram RS485 Bridge" src="images/elecram/advanced_07.png" /></a>

* Now delete the auto-generated text on the right side of the screen and copy/paste the following into that text field:

  <details>
  <summary>Click here to show / hide the YAML configuration</summary>

  ```yaml
  # copy/paste the below; use button to the right to copy all at once

  esphome:
    # Limited to 24 characters as the mac suffix is added below
    name: helios-vallox-rs485-esp
    friendly_name: Helios / Vallox RS485 Proxy ESP
    # Automatically add the mac address to the name
    # so you can use a single firmware for all devices
    name_add_mac_suffix: false

  esp32:
    variant: ESP32C6
    framework:
      type: esp-idf

  # To be able to get logs from the device via serial and api.
  logger:

  # API is a requirement of the dashboard import.
  api:
    id: api_id
    encryption:
      key: !secret elecram_api_key

  ota:
    - platform: esphome
      id: ota_esphome
      encryption:
      # password: !secret elecram_ota_password

  wifi:
    # Set up WiFi and Access Point (if no WiFi)
    ssid: !secret wifi_ssid
    password: !secret wifi_password
    ap:
      ssid: ESP-RS485-Helios Hotspot
      password: !secret wifi_password

  # In combination with the `ap` this allows the user
  # to provision wifi credentials to the device.
  captive_portal:

  network:
    enable_ipv6: false

  # UART connected to the ATOMIC RS485 Base (SKU: A131)
  # via the bottom header of the AtomS3 Lite.
  uart:
    - id: rs485_uart
      tx_pin: GPIO7
      rx_pin: GPIO6
      baud_rate: 9600

  # Uncomment the below to be able to monitor the bus traffic
  #    debug:
  #      direction: BOTH
  #      dummy_receiver: false
  #      debug_prefix: "[HELIOS/VALLOX] "
  #      after:
  #        bytes: 60
  #        timeout: 20ms

  # Expose the RS-485 port to API clients (e.g. Home Assistant).
  # The client can reconfigure baud rate, data bits, stop bits
  # and parity at runtime.
  serial_proxy:
    - id: rs485_proxy
      uart_id: rs485_uart
      name: RS-485
      port_type: RS485

  button:
    - platform: factory_reset
      id: factory_reset_button
      name: "Factory Reset"
      entity_category: diagnostic
      disabled_by_default: true

    - platform: restart
      id: restart_button
      name: "Restart"
      entity_category: config
      disabled_by_default: true
      icon: "mdi:restart"

  output:
    # Heartbeat status LED
    - platform: gpio
      id: statusLED
      pin: GPIO19
    - platform: gpio
      id: ENABLE_PIN # Enable the chip
      pin:
        number: GPIO5
        inverted: true
    - platform: gpio
      id: SHDN_PIN # Enable the chip
      pin:
        number: GPIO4
        inverted: true
      
  interval:
    - interval: 10000ms
      then:
        - output.turn_on: statusLED
        - delay: 100ms
        - output.turn_off: statusLED
  ```
  </details>

<br/>

* Click 'Save' (bottom right), then 'Install' next to it

* `Plugged into this computer` (any later installations can be done by Wifi)<br/>
    <a href="images/elecram/advanced_08.png"><img width="50%" alt="Elecram RS485 Bridge" src="images/elecram/advanced_08.png" /></a>

* It will now compile the code and upload / apply the configuration to the ESP (lots of text is appearing). After a reboot, you should be set. Your screen should look like this:<br/>
    <a href="images/elecram/advanced_10.png"><img width="90%" alt="Elecram RS485 Bridge" src="images/elecram/advanced_10.png" /></a><br/>

  Note: my log was showing a few red lines during compilation, but it appeared that everything was working correctly anyways.

That's it - congratulations, the advanced setup is complete. From now on, any configuration updates can be done OTA (over-the-air/WiFi) - you don't need to USB-connect the ESP to your PC again.

Proceed to [Commissioning / wiring](#commissioning--wiring) below.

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

Once the cabling is done, your hardware is ready to be used, and you can proceed to the [installation of the integration](./Installation-and-setup).
