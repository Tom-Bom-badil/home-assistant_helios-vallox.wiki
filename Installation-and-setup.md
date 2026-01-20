## 📝 Initial notes


<details>
  <summary><sup>(click to open / close) ??? Why isn't this just a click&run installation ??? </sup></summary>
  <blockquote><br/>
    There are several reasons I decided that this integration is to be setup the 'manual' (=classic, vanilla) way, not 'modern-style' (more or less fully automatic).<br/><br/>
    Main reason is to keep the flexibility for users to add self-defined variables and templates to the integration, and to modify what is there with more or less no programming knowledge (just modify the YAML, use your own templates etc). This will be gone once the 'modern' setup way through config & options flow with dedicated setup windowxs is implemented.<br/><br/>
    I am aware of the fact that this might be a bit tough for new HA users; but loosing flexibility is not an option for me for the time being. This might change in the future, though; implementing a config flow and a options flow isn't that hard (I have done this for other integrations before).<br/><br/>
  </blockquote>
</details>

The installation consists of the follwing steps and requires your RS485/LAN-Wifi adapter to be up and running:

- adding the code of the integration to Home-Assistantant,
- adding the integration to `configuration.yaml` to fire it up on HA start,
- configuring basic settings like adapter IP / port in `secrets.yaml`,
- HA restart and final check / adjustments,
- Option: Adding the example dashboard ([separate document](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/wiki/Dashboard-widgets-&-cards)).

<br/><br/>

## ✅ Step 1: Adding the integration to Home Assistant
<br/>

**Automatic installation:**

&nbsp;&nbsp;&nbsp;&nbsp;The integration is available on HACS as a default repository (click the button to go there):

&nbsp;&nbsp;&nbsp;&nbsp;[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tom-bom-badil&repository=home-assistant_helios-vallox&category=Integration)

1. Download and install the integration.

<br/>

**Or manual installation:**

1. Download the .zip repository from [Github](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox).
2. Copy the folder `custom_components/helios_vallox_ventilation` into HA, keep the path.

<br/>**🎉 Do _NOT_ restart Home-Assistant yet (even if it asks you to do so; we do it later). Proceed to step 2. 🎉**

<br/>

## ✅ Step 2: Editing the `configuration.yaml`

👉 Make Home-Assistant load the integration upon start (copy/paste this into **`configuration.yaml`**):

```yaml
# No indentation, must be at the outer left corner!
helios_vallox_ventilation:
  !include custom_components/helios_vallox_ventilation/vent_conf.yaml
```

👉 Keep logging short (just add `helios_vallox: error` underneath if you have an existing log config):

```yaml
# Watch indentation again - outer left.
logger:
  logs:
    helios_vallox: error
```
<details>
  <summary><sup>(click to open / close) ??? Which log levels are available (e.g. for debugging) ??? </sup></summary>
  <blockquote><br/>
  `debug` - Generates a lot (!) of log entries, detailing every action the integration performs. Huge log files in short time!<br/>
  `info`  - Summarizes every periodic read (~1 min), including warnings and errors.<br/>
  `warning` - Stays quiet during normal operation, logging only warnings and errors.<br/>
  `error` - Remains calm unless something goes wrong (preferred mode for long-term operation).
  </blockquote>
</details>

👉 Enable 'advanced features' by loading the `user_conf.yaml` on HA startup:

```yaml
# Watch out - the 'homeassistant' key already exists, just put packages underneath!
homeassistant:
  packages:
    helios_vallox:  !include custom_components/helios_vallox_ventilation/user_conf.yaml
```
<details>
  <summary><sup>(click to open / close) ??? What if I already have "packages: !include_dir_named packages" in my configuration.yaml ??? </sup></summary>
  <blockquote><br/>
    
  Unfortunately, some integration developers are a bit self-focused and put a global `packages: !include_dir_named packages` into configuration.yaml to get their own 'one-and-only' integration working. Most developers consider this as a quite very rude behaviour, because it will limit the options for other developers to define their own (more flexible) ways to import packages.<br/><br/>
  If you find this line in your system, the only option is to manually copy the file `custom_components/helios_vallox_ventilation/user_conf.yaml` into your existing `/packages` directory.<br/><br/>
  _**Note that you will loose the option of auto-updating that file through HACS in future updates; HACS will only update what it finds in custom_components (that's how HACS works; nothing I can do here). So, you will have to keep this file updated manually copy/paste it from the Github repo)!**_
  </blockquote>
</details>

<br/>**🎉 After these 3 simple edits we are done with `configuration.yaml` and proceed to `secrets.yaml`. 🎉**

<br/><br/>
## ✅ Step 3: Configuration of your individual settings in secrets.yaml

Copy/paste the following into your **`secrets.yaml`** (also located in the HA root):

```yaml
# -- ventilation: mandatory settings --
helios_vallox_ip:   192.168.178.38
helios_vallox_port: 8234        # often 502 instead

# -- ventilation: optional settings, adjust at a later time as needed --
helios_vallox_house_area:       143
helios_vallox_house_volume:     384
helios_vallox_isolation_factor: 0.3
helios_vallox_airflow_per_mode: '0,105,165,195,240,270,305,335,360'
helios_vallox_max_airflow:      360
helios_vallox_power_per_mode:   '0,20,36,50,72,92,130,160,194'
helios_vallox_max_power:        194
helios_vallox_heating_power:    1000
```

<details>
  <summary><sup>(click to open / close) ??? Tell me about those optional settings in `secrets.yaml` !!! </sup> </summary>
  <blockquote><br/>
  
  These parameters are for advanced calculations. At the beginning, you can leave these options as they are - just copy/paste it. If you are using a different model than Helios EC300 Pro and/or own a house with different area/volume (likely), you might want to adjust those parameters later in order to show your own correct data. KEEP ON TARGET - adjust this later, now it's our job to get the integration going.<br/>

  - **helios_vallox_house_area**: 142       → The area of your house (airflow / ventilation relevant area only; here 142m²).<br/><br/>
  - **helios_vallox_house_volume**: 384     → The volume of your house (airflow / ventilation relevant volume only; here 142m² x 2.5m room height = 384m³).<br/><br/>
  - **helios_vallox_isolation_factor**: 0.3 → A conversion factor; 0.3 for a house with good thermal insulation, else 0.4.<br/><br/>
  - **helios_vallox_airflow_per_mode**: '0,105,165,195,240,270,305,335,360' → The airflow for fanspeeds 0 (=off) and 1-8 in m³/h. If you don't have the calculations from the building phase of your house, use the graphs from your user manual. _**Important:**_ This is a string type, so it has to be specified as comma-separated `'s,t,r,i,n,g'` in colons - no spaces!<br/><br/>![image](https://github.com/user-attachments/assets/064203f2-ad8e-41f4-a71b-7e3c04ffe9a5)<br/><br/>
  - **helios_vallox_max_airflow**: 360      → The maximum airflow / throughput of your ventilation unit in m³/h (usually last value from airflow_per_mode).<br/><br/>
  - **helios_vallox_power_per_mode**: '0,20,36,50,72,92,130,160,194'        → The electrical power consumption for fanspeeds 0 (=off) and 1-8 in W. You can get them again from the graphs in your user manual. **Important:**_ This is a string type, so it has to be specified as comma-separated `'s,t,r,i,n,g'` in colons - no spaces!<br/><br/>![image](https://github.com/user-attachments/assets/39bc3a9e-be6d-489c-9d01-9b6fb789ff46)<br/><br/>
  - **helios_vallox_max_power**: 194        → The maximum power consumption of your ventilation unit in W (usually last value from power_per_mode).<br/><br/>
  - **helios_vallox_heating_power**: 1000   → The electrical power of your built-in pre/post heating device in W (if installed).
  </blockquote>
</details>

<br/> **🎉🎉🎉 Adjust IP + port to your adapter's settings, do the other settings later. Installation finished. 🎉🎉🎉**

<br/><br/>
## ✅ Step 4: HA restart and final check

 Now it's time to restart HA. To verify that the integration is working correctly after the restart:
- Go to **Developer Tools** in Home Assistant.
- navigate to **Entities**.
- use the search filter and enter **`ventilation`**.
You should now see all entities managed by the integration.

**Enjoy! 😊**
