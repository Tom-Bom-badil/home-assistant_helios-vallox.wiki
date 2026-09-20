<br/>

## 🔥 Upcoming in the next release 🔥

### tl;dr: Switch to `serialx`, include more registers

<details>
<summary>Click here to show / hide the list of changes</summary>

<br/>

**Update for v2026.10.1-beta2:**

- Hardened TransportError and reconnect handling,
- simplified config flow / setup of remote devices (e.g. ESP UARTs through Wifi),
- added startup delay so HA can adopt remote devices properly before first poll,
- started a [Wiki article](./esp-plug-and-play-solution) on how to setup a Plug&Play /  Wifi-based remote ESP solution (_Still work in progress!_).

### 👉 New connection options (see [discussion #51](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/discussions/51))

The setup and options flow now use a single, compact connection field instead of separate IP address / port fields.

| Connection | Example connection string | Intended use |
| :- | :- | :- |
| Transparent TCP / ser2net | `socket://192.168.178.36:502` | Regular RS485-to-Ethernet or Wifi adapters and ser2net setups - **use this for existing installations!** |
| Local USB serial adapter | `/dev/ttyUSB0` | USB/RS485 adapters directly connected to the HA host |
| Persistent local serial | `/dev/serial/by-id/...` | Locally available serial ports at the HA host|
| ESPHome Serial Proxy | select in 'Known interfaces' | RS485 connected to a remote ESPHome device (=serial port proxy)|
| Other local or virtual serial ports | `/dev/...` | Other local devices or virtual interfaces, e.g. via `socat` |

**NOTE:** The `socket://IP:Port` format replaces the former `IP` and `Port` fields used in previous versions. Existing installations should be automatically converted (please report back if not).

### 👉 Reworked config / options flow for the new connection options

As the config / options flows got too overloaded with the new options, I have decided to split up the installations into several steps:

<a href="images/v2026-10/new_flow_step1.png" target="_blank"><img width="45%" alt="image1" src="images/v2026-10/new_flow_step1.png" /></a><a href="images/v2026-10/new_flow_step2.png" target="_blank"><img width="45%" alt="image2" src="images/v2026-10/new_flow_step2.png" /></a><br/><br/>
<a href="images/v2026-10/new_flow_step3.png" target="_blank"><img width="45%" alt="image3" src="images/v2026-10/new_flow_step3.png" /></a><a href="images/v2026-10/new_flow_step4.png" target="_blank"><img width="45%" alt="image4" src="images/v2026-10/new_flow_step4.png" /></a><br/><br/>
<a href="images/v2026-10/new_flow_done.png" target="_blank"><img width="90%" alt="image5" src="images/v2026-10/new_flow_done.png" /></a>

### 👉 Added more data points (see [discussion #49](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/discussions/49))

Thanks to @chefhb for providing additional register information from an existing WAGO/Vallox installation in [Discussion #49](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/discussions/49).

| Entity / key | Description | Access |
| :- | :- | :-: |
| `binary_sensor.<prefix>_bypass_damper_position` | Bypass damper position: winter (0) / summer (1)) | read |
| `binary_sensor.<prefix>_fault_relay` | Fault relay status | read |
| `binary_sensor.<prefix>_preheating_on` | Pre-heater active | read |
| `binary_sensor.<prefix>_external_boost_switch` | External fireplace / boost switch status | read |
| `sensor.<prefix>_analog_input` | Raw mA / voltage input value (`0...255`) | read |
| `sensor.<prefix>_post_heating_target` | Current post-heating target temperature | read |
| `number.<prefix>_post_heating_setpoint` | User-configurable post-heating setpoint | read / write |

* The writable post-heating setpoint is limited to **10...30 °C**.
* The raw analog input is added as a diagnostic entity and is disabled by default.

Please note that some of these registers depend on the hardware installed in the ventilation unit. For example, post-heating is optional on some Vallox models, so the related entities may not provide meaningful values on every ventilation unit. If you don't need these entities, just disable them in Settings > Devices and Services > Entities.

### 👉 Updated local translations

All language files (currently: 12) have been updated to fit to above changes.

</details>

<br/><br/>

## 🆕 What's new in v2026.09.1 🆕

### Improve Wiki and Localizations

<details>
<summary>Click here to show / hide the list of changes</summary>

### 👉 List of changes

- rework and streamline Wiki pages for better overview
- centralize language definitions in example dashboard
- add pl, cs, sk languages to both integration and example dashboard
- rename no.json to nb.json

</details>

<br/><br/>

## 🆕 What's new in v2026.08.1 🆕

### Mostly internal improvements

<details>
<summary>Click here to show / hide the list of changes</summary>

### 👉 List of changes

- added default profiles for Vallox 110SE and Helios EC200Pro
- added a new 'alive' indicator with runtime-info attributes (`binary_sensor.yourdevicename_connection`)
- improved debug logging of the update coordinator
- improved update coordinator error handling
- fixed options flow not properly updating the coordinator at runtime

</details>

<br/><br/>

## 🆕 What's new in v2026.06.2 🆕

### Config flow, extended writes, new fan entity, reset filter warning

<details>
<summary>Click here to show / hide the list of changes</summary>

### 👉 List of changes

- Add config flow for editing ventilation settings after initial setup,
- add (again) broadcasting register writes to all mainboards and remotes,
- add `fan.<your_prefix>` entity to enable connection to Apple HomeKit, Google Home, Amazon Alexa, HA Voice Assist and others.<br/>_(note that this entity has to use `%` instead of fan speeds `1..8` to work properly; 100%=fan speed 8)_
- add `reset filter warning` button,
- add button for `softboost_start_stop` that can be used on any dashboard and by any automation (first set time / duration / fireplace mode, then click button - done),
- moved `softboost_active` indicator from switch to binary_sensor, as we now have a button for start/stop,
- rework the bus sniffing tool (usage: open shell, cd into tools, adjust IP+Port in sniffer.py, run `python3 ./sniffer.py`).

**Example dashboard users:**
- The button_card_templates remain unchanged, no need to edit the RAW dashboard YAML again.
- However, the page code has changed for the new start/stop button and the indicator change from switch → binary sensor, so it is advised to replace the entire page again (easiest way is to just add a new view, then copy/paste code).

</details>


<br/><br/>

## 🆕 What's new in v2026.06.1 🆕

### Major integration rework

> [!IMPORTANT]
> The v2026.06.1 is a major release with 🔴 **_breaking changes_** 🔴. Major parts of the integration have been reworked. After updating, the integration, dashboard, templates and automations will need to be reconfigured or updated.

<details>
<summary>Click here to show / hide the list of changes</summary>

### 👉 List of changes

  - **New setup wizard:** The integration is now configured through Home Assistant’s step-by-step config flow - no more manual `configuration.yaml` editing during installation.
  
  - **Multi-device support:** You can now configure more than one Helios/Vallox ventilation unit and choose a unique / individual entity prefix for each device (default: `vevntilation` for backwards compatibility with your existing entity ID's). A new 'select' provides a list of all known ventilation units for easy switching on your dashboard.
  
  - **Auto-detection of CO₂ and Humidity sensors:** Humidity control settings were completed, and optional CO₂/rH entities are handled more cleanly depending on the installed sensors.
  
  - **New Softboost function:** Timed boost ventilation is now handled directly by the integration, without extra YAML timers, helpers or automations.
  
  - **Better Home Assistant entities:** Writable settings such as fan speed, setpoints and service settings are now available as proper Home Assistant controls instead of sensor-based workarounds.
  
  - **More robust RS485 communication:** Bus handling was improved to better tolerate communication errors, socket issues and setups with more than one Home Assistant instance.
  
  - **Improved example dashboard:** The example dashboard and Soft Remote Control were reworked and updated, including the new Softboost page and improved button-card templates. Note that you MUST update the YAML of both the view and the button_card_templates to get the dashboard working again with this new release.
  
  - **Dashboard files like pictures are now auto-installed:** We found a way how to include the dashboard files in HACS, so everything is now automatically distributed along with the integration update.
  
  - **More translations:** The integration and dashboard now include more languages, including German, English, Finnish, French, Spanish, Dutch, Danish, Swedish and Norwegian.
  
  - **Better upgrade handling:** Compatibility files and warnings were added to make updates from older YAML-based installations easier to diagnose.
  
  - **Faster visible updates:** Derived values such as airflow and power consumption now update immediately after changing the fan speed.
  
  - **New device profile:** Added preset data for the `Vallox 090SE`, `Helios 300 Pro` and `ValloPlus 500 SE`. If you own a diffenrent model,please report back your preset so we can include it in future releases.
  
  - **Changed entities:**<br/>
    
    _Domain changed from `sensor` to `number`:_<br/>
    sensor.ventilation_fanspeed              → number.{prefix}_fanspeed<br/>
    sensor.ventilation_initial_fanspeed      → number.{prefix}_initial_fanspeed<br/>
    sensor.ventilation_max_fanspeed          → number.{prefix}_max_fanspeed<br/>
    sensor.ventilation_bypass_setpoint       → number.{prefix}_bypass_setpoint<br/>
    sensor.ventilation_preheat_setpoint      → number.{prefix}_preheat_setpoint<br/>
    sensor.ventilation_defrost_setpoint      → number.{prefix}_defrost_setpoint<br/>
    sensor.ventilation_defrost_hysteresis    → number.{prefix}_defrost_hysteresis<br/>
    sensor.ventilation_input_fan_percent     → number.{prefix}_input_fan_percent<br/>
    sensor.ventilation_output_fan_percent    → number.{prefix}_output_fan_percent<br/>
    sensor.ventilation_service_interval      → number.{prefix}_service_interval<br/>
    sensor.ventilation_service_due_months    → number.{prefix}_service_due_months<br/><br/>
    _Domain changed from `switch` to `select`:_<br/>
    switch.ventilation_boost_mode   → select.{prefix}_boost_mode<br/>
    switch.ventilation_winter_mode  → select.{prefix}_winter_mode<br/><br/>
    _New entities (note that CO₂/Humidity entities will be hidden if no sensors are detected):_<br/>
    select.helios_vallox_ui_device_select (internal use by example dashboard)<br/>
    number.helios_vallox_ui_display_select (internal use by example dashboard)<br/>
    number.helios_vallox_ui_display_index (internal use by example dashboard)<br/>
    number.{prefix}_softboost_level  (internal use by example dashboard)<br/>
    number.{prefix}_softboost_duration  (internal use by example dashboard)<br/>
    switch.{prefix}_softboost_active  (internal use by example dashboard)<br/>
    switch.{prefix}_softboost_fireplace_mode  (internal use by example dashboard)<br/>
    select.{prefix}_humidity_control_mode<br/>
    number.{prefix}_basic_humidity_level<br/>
    number.{prefix}_co2_setting_value<br/>
  
  Big thanks to @wertzui, who made a huge PR that was kicking off this integration rework.<br/>
  Also big thanks to all the other contributors who helped with ideas and testing (particularly @suutatim, @rwadev8, @ragg987).

</details>
