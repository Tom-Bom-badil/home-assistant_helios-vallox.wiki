<br/><br/>



<br/><br/>

## 🆕 What's new in v2026.06.1 🆕

> [!IMPORTANT]
> The v2026.06.1 is a major release with 🔴 **_breaking changes_** 🔴. Major parts of the integration have been reworked. After updating, the integration, dashboard, templates and automations will need to be reconfigured or updated.

<details>
<summary>Click here to show / hide the list of changes</summary>

  <br/>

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
