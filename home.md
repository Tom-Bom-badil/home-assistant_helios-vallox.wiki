## Introduction

This is a Home Assistant integration that enables communication with specific Helios / Vallox ventilation systems via the built-in RS485 interface. The integration implements bi-directional communication for reading and writing system registers and coils. It is based on the [SmartHomeNG-Helios plugin](https://github.com/Tom-Bom-badil/SmartHomeNG-Helios/wiki), which has been in use since 2014 in my previous home automation system with a Helios EC 300 Pro.

Over the years, users have used the plugin on various models o both manufacturers. Also, documentation shows there are more models using the same proprietary protocol:

| **Active installation**         | **_Should_ work**              |
|---------------------------------|--------------------------------|
| Helios EC 200 Pro R/L           | Vallox 096 SE                  |
| Helios EC 300 Pro R/L           | Vallox 110 SE                  |
| Helios EC 500 Pro R/L           | Vallox 121 SE *                |
| Vallox 090 SE                   | Vallox 150 SE                  |
| Vallox 910 SE                   | Vallox 270 SE                  |
| Vallox Digit SE                 | Vallox Digit SE 2              |
| Vallo Plus 350 SE               | Vallo Plus 500 SE              |
| Vallo Plus 510 SE               |                                |
| Vallox 130D **                  |                                |

(*) both both versions with and without front heating module<br/>
(**) 130D with adjustments in `const.py`, as some of the registers have different addresses

This screenshot demonstrates how the data provided by this integration can be visualized in Home Assistant:

![image](https://github.com/user-attachments/assets/0628f75e-3c4b-4377-a5bd-18d40fefc75d)

## What data can I get?

By default, the integration polls the device approximately every minute and reads around 30 registers and coils (r/w indicates writable items, r/o read-only items):

**Fans:**
- (r/w) fanspeed<br/>_The currently set fan speed (1..8)._
- (r/w) initial_fanspeed<br/>_Fan speed after powering on (1..8)._
- (r/w) max_fanspeed<br/>_Maximum settable fan speed (1..8)._
- (r/w) output-/input_fan_percent<br/>_Reduction of each fan (if any)._
- (r/w) output-/input_fan_off<br/>_Off-switch for both fans (e.g. for defrost or fireplace boost)._

**Temperatures:**
- (r/o) outside_temp, inlet_temp, outlet_temp, exhaust_temp<br/>_The NTC5K temperature sensor measurements in °C._

**Status:**
- (r/o) remote control LEDs 1..4<br/>_Power, CO<sub>2</sub> warning, humidity warning, winter mode_
- (r/o) remote control indicators<br/>_Clean filter, heating active, system fault, service required_
- (r/o) boost status<br/>_Boost on/off, and remaining minutes if on_
- (r/o) system faults<br/>_Any errors or faults detected_
- (r/o) heating status<br/>_pre/post heating active or not_
- (r/w) service time remaing<br/>_service due in x months_

**Settings:**
- (r/w) On/off switch<br/>_Power off or on_
- (r/w) Boost mode<br/>_Fireplace or normal bost_
- (r/w) Defrost start / hysteresis<br/>_Automatic (de-)activation at x °C_
- (r/w) Pre-/post heating<br/>_Automatic activation at x °C_
- (r/w) Service interval<br/>_Reminder after x months_
- (r/w) Summer / winter mode<br/>_Controls use of bypass_

Additional variables can be added by modifying both `const.py` and `vent_conf.yaml` without the need for reprogramming or changing the integration’s code.

## What is needed?

You will need:

- An RS485-to-LAN/WiFi adapter of your choice (a list of tested adapters and their setup can be found [here](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/wiki/Appendix-1-%E2%80%90-Tested-adaptors)),
- A short cable (20–30 cm) with at least two wires (four wires if the converter is to be powered by the bus).

There’s no need to be overly selective about the cable. In the predecessor of this integration, I successfully ran my adapter 24/7 for 10 years using two single NYM 1.5 mm² wires; no errors, always stable.