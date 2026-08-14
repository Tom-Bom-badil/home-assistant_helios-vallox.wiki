
This is a Home Assistant integration that enables communication with specific Helios / Vallox ventilation systems via the built-in RS485 interface. It is based on my old [SmartHomeNG Helios plugin](https://github.com/Tom-Bom-badil/SmartHomeNG-Helios/wiki), which has been in 24/7 use since 2014 in my previous home automation system with a Helios EC 300 Pro.

<br/><img width=100% alt="pic1" src="https://github.com/user-attachments/assets/0628f75e-3c4b-4377-a5bd-18d40fefc75d" />

<br/><img width=100% alt="pic2" src="https://github.com/user-attachments/assets/73d53c99-5a01-43ab-8190-f305bbff503c" />

<br/><img width=100% alt="pic3" src="https://github.com/user-attachments/assets/e686c02f-8eb3-4fa0-8f01-034c5d68046d" />


## Supported ventilation models

Over the years, users have installed the plugin on various models from both manufacturers. Additionally, documentation indicates that more models use the same proprietary protocol.

**Confirmed installations:** _`Helios EC 200 Pro R/L`, `Helios EC 300 Pro R/L`, `Helios EC 500 Pro`, `Vallox 130D *`, `Vallox 080SE`, `Vallox 090SE`, `Vallox 096SE`, `Vallox 110SE`, `Vallox 121SE`, `Vallox 145SE`, `Vallox 150SE`, `Vallo Plus 350SE`, `Vallo Plus 500SE`, `Vallo Plus 510SE`, `Vallox 910SE`, `Vallox Digit SE`._

**Should_ work:** _`Vallox 150 SE / 270SE`, `Vallox Digit SE2` (there are likely more).<br/>
(Please report back if you got the integration running on one of these models, thanks in advance!)_

<sub><sup>*</sup> 130D with adjustments in `const.py`, as some of the registers have different addresses, see [old wiki](https://github.com/Tom-Bom-badil/SmartHomeNG-Helios/wiki).</sub><br/>
<sub><sup>**</sup> both versions with and without front heating module<br/></sub>

The integration implements bi-directional communication for reading and writing registers and coils. Additional registers can be added without programming - simply include them in the configuration files (e.g., for individual CO<sub>2</sub> and humidity sensor setups).

A writing service with register and data validation ensures safe control of your ventilation using standard HA automations. Want to have fresh air in your house every night at 3 a.m. for 30 minutes? Just click a boost ventilation together in the HA automations screen (see examples [here on the Wiki](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/wiki/Writing-values-to-the-ventilation)).

A list of tested RS485-LAN/WiFi adapters allows you to plug everything together without soldering tiny add-on boards or step-down converters - no need for own experiments.


## What data can I get?

By default, the integration polls the device approximately every minute and reads more than 60 registers and coils (r/w indicates writable items, r/o read-only items):

| **Status** | **Settings** |
|:----------|:-----------|
| (r/o) **remote control LEDs 1..4**<br> _Power, CO<sub>2</sub> warning, humidity warning, winter mode_ | (r/w) **On / off switch**<br> _Power off or on_ |
| (r/o) **remote control indicators**<br> _Clean filter, heating active, system fault, service required_ | (r/w) **Boost mode**<br> _Fireplace or normal boost_ |
| (r/o) **boost status**<br> _Boost on/off, and remaining minutes if on_ | (r/w) **Defrost start / hysteresis**<br> _Automatic (de-)activation at x °C_ |
| (r/o) **system faults**<br> _Any errors or faults detected_ | (r/w) **Pre-/post heating**<br> _Automatic activation at x °C_ |
| (r/o) **heating status**<br> _Pre/post heating active or not_ | (r/w) **Service interval**<br> _Reminder after x months_ |
| (r/w) **service time remaining**<br> _Service due in x months_ | (r/w) **Summer / winter mode**<br> _Controls use of bypass_ |
|<br/>||
| **Fans** | **Measurements** |
| (r/w) **fanspeed**<br> _The currently set fan speed (1..8)._ | (r/o) **outside / inlet / outlet / exhaust temp**<br> _The NTC5K temperature sensor measurements in °C._ |
| (r/w) **initial_fanspeed**<br> _Fan speed after powering on (1..8)._ | (r/o) **CO<sub>2</sub> Level (if sensors are installed)**<br>the corresponding setpoint is writeable|
| (r/w) **max_fanspeed**<br> _Maximum settable fan speed (1..8)._ | (r/o) **Humidity levels (if sensors are installed)**<br> the corresponding setpoint is writeable |
| (r/w) **output-/input_fan_percent**<br> _Reduction of each fan (if any)._ | |
| (r/w) **output-/input_fan_off**<br> _Off-switch for both fans (e.g. for defrost or fireplace boost)._ | |


## Extras

- The integration will implement it's own `soft-boost` function, making it much easier to launch the boost mode (fireplace or not) with many simple options. Even from your mobile phone.<br/>Want to use the ventilation's built-in boost instead? Well, just do it, feel free - it's also available.
- The integration `derives / calculates` a bunch of `values` from operational parameters, which are not available on your hardware remote control (current airflow, power consumption, temperature balance, required airflow adjusted to your specific house etc.).
- A 1:1 `soft remote control`, optimized for mobile phose, replaces your hardware remote control at the wall - while you are sitting on your sofa. Well, actually it doesn't really 'replace' it - both can be used _simultaneously_ (if you want to get up from your sofa). ;)


## What is needed?

You will need:

- An RS485-to-LAN/WiFi adapter of your choice (a list of tested adapters and their setup can be found [here](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/wiki/Appendix-1-%E2%80%90-Tested-adaptors)),
- A short cable (20–30 cm) with at least two wires (four wires if the converter is to be powered by the bus).

There’s no need to be overly selective about the cable. In the predecessor of this integration, I successfully ran my adapter 24/7 for 10 years using two single NYM 1.5 mm² wires; no errors, always stable.


## Just one more thing - a ready-made "Example Dashboard"

See screenshots above: A multi-language copy/paste dashboard is available [here on the Wiki](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/wiki/Installation-and-setup#-step-3-optional-preparations-for-the-example-dashboard).

Languages that are currently supported: 🇨🇿 Czech (`cs`), 🇩🇰 Danish (`da`), 🇩🇪 German (`de`), 🇬🇧 English (`en`), 🇪🇸 Spanish (`es`), 🇫🇮 Finnish (`fi`), 🇫🇷 French (`fr`), 🇳🇴 Norwegian Bokmål (`nb`), 🇳🇱 Dutch (`nl`), 🇵🇱 Polish (`pl`), 🇸🇰 Slovak (`sk`), 🇸🇪 Swedish (`sv`). _(let me know if a language should be missing, it's easy to add)_

<br/>

<div align="center" font-size="large">**❤️ Thank you for your interest in the integration, enjoy it! :) ❤️**</div>