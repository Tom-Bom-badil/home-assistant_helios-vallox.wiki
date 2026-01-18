The installation consists of the follwing steps:
- Adding the integration to Home Assistant.
- Adding the mixed-mode YAML configuration.
- Configuration of the settings in secrets.yaml.
- Optional step 3: Adding the example dashboard.
<br/><br/>

## 🐳 Step 1: Adding the integration to Home Assistant
<br/>

**Automatic installation:**

The integration is available on HACS as a default repository (click the button to go there):

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tom-bom-badil&repository=home-assistant_helios-vallox&category=Integration)

1. Download and install the integration.
2. Do _NOT_ restart Home-Assistant yet, proceed to step 2.
<br/>

**Or manual installation:**

1. Download the repository of the integration from [Github](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox).
2. Copy the folder `custom_components/helios_vallox_ventilation` into your HA /config directory.
3. Do _NOT_ restart Home-Assistant yet, proceed to step 2.

<br/><br/>
## 🐳 Step 2: Adding the mixed-mode YAML configuration to `configuration.yaml`

.1 To ensure that Home Assistant loads the integration on HA startup, copy/paste the following to your **`configuration.yaml`** file in the HA root:
```yaml
# No indentation, must be at the outer left corner!
helios_vallox_ventilation:
  !include custom_components/helios_vallox_ventilation/vent_conf.yaml
```

<br/>.2 Next we will keep logging short (if you have other logs configured already, just add the line `helios_vallox: error` underneath it):
```yaml
# Watch indentation again - outer left.
logger:
  logs:
    helios_vallox: error
```
<details>

  <summary><sub>(click to open / close)</sub> ??? Which log levels are available (e.g. for debugging) ???</summary>

  <blockquote>

  `debug` - Generates a lot (!) of log entries, detailing every action the integration performs. Huge log files in short time!<br/>
  `info`  - Summarizes every periodic read (~1 min), including warnings and errors.<br/>
  `warning` - Stays quiet during normal operation, logging only warnings and errors.<br/>
  `error` - Remains calm unless something goes wrong (preferred mode for long-term operation).

  </blockquote>

</details>

<br/>.3 To enable some of the advanced features the integration offers, we will make sure the `user_conf.yaml` file is loaded on HA startup:
```yaml
# Watch out - the 'homeassistant' key already exists, just put packages underneath!
homeassistant:
  packages:
    helios_vallox:  !include custom_components/helios_vallox_ventilation/user_conf.yaml
```
<details>

  <summary><sub>(click to open / close)</sub> ??? What if I have "packages: !include_dir_named packages" already in my configuration.yaml ???</summary>
  <blockquote>
  <small>
  Unfortunately, some integration developers are a bit self-focused and require a global `packages: !include_dir_named packages` to be put in configuration.yaml to get their own 'one-and-only' integration working. Most developers consider this as a quite very rude behaviour, because it will limit the options for other developers to define their own (more flexible) ways to import packages.

  <br/>If you find this line in your system, the only option is to manually copy the file `custom_components/helios_vallox_ventilation/user_conf.yaml` into the `/packages` directory.

  _**Note that you will loose the option of HACS auto-updating that file in future updates; HACS will only update what it finds in custom_components (that's how HACS works; nothing I can do here). So, you will have to keep this file updated manually!**_
  <small>
  </blockquote>

</details>

<br/><br/>
## 🐳 Step 3: Configuring the RS485-to-LAN/WiFi Adapter and optional settings in secrets.yaml

Copy/paste the following and specify the IP and port of your RS485 adapter in **`secrets.yaml`** (also located in the HA root). Adjust the values to match your setup:

```yaml
# ventilation: mandatory settings
helios_vallox_ip:   192.168.178.38
helios_vallox_port: 8234

# ventilation: new optional settings for dasboard cards; these are for my house and a Helios EC300Pro, adjust as needed
helios_vallox_house_area: 143              # your house in m²
helios_vallox_house_volume: 384            # your house in m³
helios_vallox_isolation_factor: 0.3        # 0.3 = insulated house, 0.4 = not insulated
helios_vallox_airflow_per_mode: '0,105,165,195,240,270,305,335,360'  # airflow in m³/h according to manual / ventilator curves
helios_vallox_max_airflow: 360             # max airflow m³/h
helios_vallox_power_per_mode: '0,20,36,50,72,92,130,160,194'  # power consumption in W according to manual
helios_vallox_max_power: 194               # max power W
helios_vallox_heating_power: 1000          # power consumption of pre-/post heating if switched on W
```

Here a description of the options:

### Mandatory settings

This MUST be set to get the integration up and running:

- **helios_vallox_ip**     ----->     The IP address of your LAN/Wifi-RS485 adaptor.
- **helios_vallox_port**   ----->   The port to connect to your LAN/Wifi-RS485 adaptor.

### Optional settings

These are parameters for the calculations that are used in various dashboard cards. At the beginning, you can leave these options as they are - just copy/paste it. If you are using a different model than Helios EC300 Pro and/or own a house with different area/volume etc, you might want to adjust those parameters later in order to show your own correct data.

<details>
<summary>(click here to show / hide detailed explanations for all settings)</summary>

  - **helios_vallox_house_area**: 142       -----> The area of your house (airflow / ventilation relevant area only; here 142m²).
  - **helios_vallox_house_volume**: 384     -----> The volume of your house (airflow / ventilation relevant volume only; here 142m² x 2.5m room height = 384m³).
  - **helios_vallox_isolation_factor**: 0.3 -----> A conversion factor; 0.3 for a well isolated house, else 0.4.
  - **helios_vallox_airflow_per_mode**: '0,105,165,195,240,270,305,335,360' -----> The airflow for fanspeeds 0 (=off) and 1-8 in m³/h. If you don't have the calculations from the building phase of your house, use the graphs from your user manual.<br/>_**Important:**_ This is a string type, so it has to be specified as 'string' - no spaces!<br/>![image](https://github.com/user-attachments/assets/064203f2-ad8e-41f4-a71b-7e3c04ffe9a5)
  - **helios_vallox_max_airflow**: 360      -----> The maximum airflow / throughput of your ventilation unit in m³/h (usually last value from airflow_per_mode).
  - **helios_vallox_power_per_mode**: '0,20,36,50,72,92,130,160,194'        -----> The electrical power consumption for fanspeeds 0 (=off) and 1-8 in W. You can get them again from the graphs in your user manual.<br/>_**Important:**_ This is a string type, so it has to be specified as 'string' - no spaces!<br/>![image](https://github.com/user-attachments/assets/39bc3a9e-be6d-489c-9d01-9b6fb789ff46)
  - **helios_vallox_max_power**: 194        -----> The maximum power consumption of your ventilation unit in W (usually last value from power_per_mode).
  - **helios_vallox_heating_power**: 1000   -----> The electrical power of your built-in pre/post heating device in W (if installed).

</details>

Once you have done at least the mandatory settings, you should **restart Home Assistant**. After the restart, the integration should be fully functional.

The optional parameters can be changed / adjusted at any later time in secrets.yaml. There is no need to restart HA after those changes; just reloading the YAML from developer tools is sufficient.

## **Final Check**

To verify that the integration is working correctly:

1. Go to **Developer Tools** in Home Assistant.
2. Navigate to **Entities**.
3. Use the search filter and enter **`ventilation`**.

You should now see all entities managed by the integration. **Enjoy!** 
