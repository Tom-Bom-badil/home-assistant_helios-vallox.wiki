## **Installation Methods**

There are two ways to install the integration:

1. **Using HACS** - Install it as a custom/user-defined repository.
2. **Manual Installation** - Copy all files manually.

The configuration steps after installation are the same for both methods.


## **Installation via HACS**

Just follow the normal **HACS** installation procedure - since 05/2025 the integration is officially listed on HACS as a default repository, so no special instructions for custom installation needed anymore.

**Hint:** _Do **NOT** restart Home Assistant after copying files, even if HA tells you so - we will do this after the configuration._


## **Manual Installation**

1. Open the repository on [GitHub](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox).
2. Download the repository as a ZIP file and extract it.
3. Navigate to the folder:
   **`custom-components/helios-vallox-ventilation`**
4. Open **Home Assistant**, either via SMB/Samba or in an editor of your choice (e.g., **VS Code Server**).
5. Create the following directory in your HA root:
   **`<HA-Root>/custom-components/helios-vallox-ventilation`**
6. Copy all files from **`custom-components/helios-vallox-ventilation`** from the ZIP into this new directory.


## **Configuration**

### **1. Adding the Integration to `configuration.yaml`**

The integration is pre-configured with a fixed number of known registers. Unless you have additional components (e.g., **CO₂** or **humidity sensors**), no further modifications are necessary.

To ensure that Home Assistant loads the integration at startup, add the following entry to your **`configuration.yaml`** file in the HA root (no indentation, aligned to the left):

```yaml
helios_vallox_ventilation:
  !include custom_components/helios_vallox_ventilation/vent_conf.yaml
```
To prevent excessive log messages, we will now reduce the log level in **`configuration.yaml`** (if you already have log levels configured for other integrations, add this under the existing section):

```yaml
logger:
  logs:
    helios_vallox: error
```

<details>
<summary>_(click here to show / hide a list of supported log levels)_</summary>

  <small>&nbsp;&nbsp;&nbsp;&nbsp;`debug` - Generates a lot (!) of log entries, detailing every action the integration performs. Huge log files in short time!<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`info`  - Summarizes every periodic read (~1 min), including warnings and errors.<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`warning` - Stays quiet during normal operation, logging only warnings and errors.<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`error` - Remains calm unless something goes wrong (preferred mode for long-term operation).</small>
  
</details>

The final configuration step is optional: If you are planning to use the optional features, caculations and cards that come with the integration, add the following to your `configuration.yaml`:

```yaml
homeassistant:      # watch out - in most cases, this key already exists!
  packages:
    helios_vallox:  !include custom_components/helios_vallox_ventilation/user_conf.yaml
```

### **2. Configuring the RS485-to-LAN/WiFi Adapter and optional settings in secrets.yaml**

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

Once you have set at least the mandatory options, you can now **restart Home Assistant**. After the restart, the integration should be fully functional.

The optional parameters can be changed / adjusted at any later time in secrets.yaml. There is no need to restart HA after those changes; just reloading the YAML from developer tools is sufficient.

## **Final Check**

To verify that the integration is working correctly:

1. Go to **Developer Tools** in Home Assistant.
2. Navigate to **Entities**.
3. Use the search filter and enter **`ventilation`**.

You should now see all entities managed by the integration. **Enjoy!** 
