# Upgrading the HA integration `Helios/Vallox Ventilation` to v2026.06beta

> [!IMPORTANT]
> Please follow this guide carefully. In v2026.06, the integration has imroved _a lot_ (thanks to the work of @wertzui). However, this comes with quite a bunch of breaking changes.

## Step 1: Clean up HA (de-installation of the old YAML-based version)
- Edit your `configuration.yaml` and remove the integration from being loaded; also remove the `user_conf.yaml` from packages (make sure to delete the file manually from the `/packages` directory if you have copied it there during installation!):

<p align="center"><img width=90% alt="image1" src="images/beta_v2026-06/conf_changes.png" /></p>

- Restart HA (normal restart); then go to 'Devices and Services' -> 'Entities' tab, filter for 'ventilation'; delete any remaining entities of the old integration (if any),
- It is now recommended to reboot the Core (not HA only) at this point - this will let let HA auto-cleanup the registry and any remains.

## Step 2: Update the integration
- Most simple way is by pressing Ctrl + clicking this button here:<br/>[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tom-bom-badil&repository=home-assistant_helios-vallox&category=Integration)<br/>(_OR_ open HACS manually, filter for 'helios' and select the Helios/Vallox integration)
- click the three-dot menu on the top-right, choose 'Update information',
- click that three-dot menu again and choose '(Re)Download',
- a window will appear that lets you choose from all available releases,
- pick the topmost item (it's marked as `Pre-release`),
- choose 'Download' (you only need to restart HA when asked to do so). Done.

## Step 3: Add your ventilation(s)

- Most simple way is by pressing Ctrl + clicking this button here:<br/>[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=helios_vallox_ventilation)<br/>(_OR_ go to 'Settings' → 'Devices and Services' → '+ Add integration' button → Filter for 'helios' → Click the `Helios/Vallox` integration),<br/><br/>
- the new config flow will guide you now through the setup:<br/><br/>
  - **Step 3.1:**<br/><img width="600px" src="images/beta_v2026-06/step1.png" />

  - **Step 3.2:**<br/><img width="600px" src="images/beta_v2026-06/step2.png" /><br/>You can name the device(s) to your liking (e.g. just `KWL`, or `KWL Apartment 1`, `KWL Apartment 2`).<br/><br/>**But:** If you have existing automations / helpers from the old version of the integration, you should keep the name `ventilation`, or you _MUST_ adjust all automations / helpers to address the new entity ID correctly (like e.g. old: `ventilation_fanspeed` → new: `kwl_apartment_1_fanspeed`)!<br/><br/>**Additional note on the above example:** `fanspeed`has moved from the sensor platform to number (old: `sensor.ventilation_fanspeed`  → new: `number.ventilation_fanspeed` or `number.kwl_apartment_1_fanspeed` etc).

  - **Step 3.3:**<br/><img width="600px" alt="image1" src="images/beta_v2026-06/step3.png" /><br/>These values are needed for proper calculations of current air volume, current power consumption etc etc.<br/> If you don't know the exact values for your device (they are stated in the texts and the diagrams in your user manual - _RTFM_ 😉), leave the default values shown here, and adjust them anytime later in `Settings > Devices and Services`. Just press 'Submit' to skip this step for now.

  - **Step 3.4:**<br/><img width="600px" src="images/beta_v2026-06/step4.png" /><br/>These values are needed for proper calculation of the required minimum airflows for different scenarios (according to the German DIN 1946-6 / Norm for the proper planning of house ventilation devices; see Wiki Appendix).

  - **Step 3.5:**<br/><img width="600px" src="images/beta_v2026-06/step5.png" /><br/>HA pops up this window after successful installation of _any_ device (not just the ventilation. You can assign a name again for the device (you can use the same as in the steps before, or choose a different one - as you like). Look at these two pictures to see the difference:<br/><br/>`Settings > Devices and Service > Helios/Vallox`:<br/><img width="600px" src="images/beta_v2026-06/names_vs_ids_1.png" /><br/><br/>`Settings > Developer Tools` (filtered for 'kwl'):<br/><img width="600px" src="images/beta_v2026-06/names_vs_ids_2.png" /><br/>


> [!NOTE]
>
> **The integration is now ready-to-use.**
>
> **Beta testers:** Please send me some screenshots in the [discussion about the new version](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/discussions/37), so I can check if everything is running as expected:
> - Main screen: `Settings > Devices and Service > Helios Pro / Vallox SE Ventilation`
> - Your device: Same place, just click you device in addition
> - Entities list: `Settings > Developer Tools` > Filter for your unique device name, e.g. 'kwl'`
>
> **Everyone:** Nowadays it's easy to add further languages. As per now, we have English and Germany; you can request for further languages in above linked thread, too.


## Adjust the example dashboard (only if you are using it)

### Replacing the custom:button-card templates

- Click pencil ✎ top-right on your dashboard for edit mode, then choose `RAW configuration editor` from the 3-dots menu.
- In the YAML, select all lines that belong to `button_card_templates:` (including that line). Make sure you select carefully, and only what belongs to this key / is indented exactly below it!
- Click the text below to open the replacement code, use the button at the right to copy the entire code to your clipboard at once.
- Paste into the selected HA dashboard YAML (=replace it), save, done.

<br/>
<details>
<summary>Click here to show / hide the template code - use the button to the right to copy</summary>

```yaml

```
</details><br/><br>

_Note: This step will be easier in the future, as Rom Rider has accepted (and implemented already) the feature request to make templates available in a file. It's currently on beta testing, too. In future vesrions, the template will be auto-delivered to you by HACS._
<br/><br/>

---

### Replacing the view / dashboard page

- Click the pencil ✎ top-right on your dashboard for edit mode, then click the other pencil next to the page you want to edit.
- Click into the YAML, press Ctrl+A to select all, delete it (page is empty after).
- Click the text below to open the replacement code, use the button to the right to copy the entire code to your clipboard at once.
- Paste into the HA page YAML, save, done.

<details>
<summary>Click here to show / hide the page code - use the button to the right to copy</summary>

```yaml

```

---


## Further notes, Q&A

> [!NOTE]
> **Notes on local translations**<br/>
> Home Assistant's translation system is centralized at the backend level. Entity names and ID's are generated / loaded once when the integration is set up and initialized:
> - Entity IDs are always generated from the configured entity prefix and stable English keys, for example: `number.kwl_fanspeed`, `sensor.kwl_temperature_outdoor_air`, `select.kwl_winter_mode`,
> - Entity names and are based on the **backend system language setting**, not on individual user frontend language preferences.
>
> While this is pretty simple for the ID's (always English, never changing), it's more complicated for the names:
> - **Backend set to de_DE** → _All_ users will see entity names in German, regardless of what their account / frontend language is set to, and of the language is to in their browser.
> - **Backend set to en_US** → _All_ users will see entity names in English.
>
> There is no easy, standard Home Assistant solution to display different entity names per user setting or browser setting on the same HA system. All users share the same entity names based on the backend's system language setting. Also, note that entity names might be cached internally by Home Assistant; for changing it to another language, it might be necessary to delete and re-add the entire integration (with a HA reboot in between).
