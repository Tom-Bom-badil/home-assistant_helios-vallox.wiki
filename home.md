
<br/><br/>
# Please note: This Wiki is currently under construction!
<br/><br/>


## Introduction

This is a Home Assistant custom integration that enables the communication with specific Helios/Vallox ventilation systems via the built-in RS485 interface. The integration implements a bi-directional communication for reading and writing system registers and coils.

It builds on the foundation of the SmartHomeNG-Helios plugin ([see here](https://github.com/Tom-Bom-badil/SmartHomeNG-Helios/wiki)), which has been in use since 2014 in my previous home automation setup with a Helios EC 300 Pro. Over the years, users have confirmed that the following models are also compatible:

- Helios EC 200 Pro R/L
- Helios EC 300 Pro R/L
- Helios EC 500 Pro R/L
- Vallox 090 SE
- Vallox 910 SE
- Vallox Digit SE
- Vallo Plus 350 SE
- Vallo Plus 510 SE
- Vallox 130D (not all registers reported working as some have different addresses, see old wiki)

Reportedly, the following models should work, too (please report back if you can confirm any of them):

- Vallox 096 SE
- Vallox 110 SE
- Vallox 121 SE (both versions with and without front heating module)
- Vallox 150 SE
- Vallox 270 SE
- Vallox Digit SE 2
- Vallox ValloPlus SE 500

This screenshot demonstrates how the data provided by this integration can be visualized in HA:

![image](https://github.com/user-attachments/assets/0628f75e-3c4b-4377-a5bd-18d40fefc75d)

## What data can I get?

By default, the integration will poll the device every ~1 minute, and will read out ~30 registers and coils (r/w indicates writeable items, r/o read-only items):

**Fans:**
- (r/w) fanspeed<br/>_The currently set fan speed (1..8)._
- (r/w) initial_fanspeed<br/>_Fan speed after powering on (1..8)._
- (r/w) max_fanspeed<br/>_Maximum settable fan speed (1..8)._
- (r/w) output-/input_fan_percent<br/>_Reduction of each fan (if any)._
- (r/w) output-/input_fan_off<br/>_Off-switch for both fans (e.g. for defrost or fireplace boost)._

**Temperatures:**
- (r/o) outside_temp, inlet_temp, outlet_temp, exhaust_temp<br/>_The NTC5K temperature sensor measurements in °C._

**Status:**
- (r/o) remote controls LED 1..4 (power, CO<sub>2</sub> warning, humidity warning, winter mode)
- (r/o) remote controls display icons (clean filter, heating active, system fault, service required)
- (r/o) boost status and remaining minutes if on
- (r/o) errors / faults (if any)
- pre/post heating active
- service due in months
- boost mode indicator

**Settings:**
- (r/w) automatic defrost mode activation °C
- (r/w) defrost hysteresis °C
- automatic pre-/post-heating activation °C
- (r/w) service reminder interval
- (r/w) summer / winter mode
- (r/w) switch switch

Further variables can be added by modifying both `const.py` and `vent_conf.yaml` without the need of re-programming / changing the code of the integration. 

## What is needed?

You will need:

- A RS485-to-LAN/WiFi adapter of your choice (a list of tested adapters and their setup can be found here),
- a short cable (20–30 cm) with at least two wires (five wires if the converter is powered by the bus).

There’s no need to be picky on the cable. In the predecessor of this integration, I successfully ran my adapter 24/7 for over 8 years, using two single NYM 1.5 mm² wires.
