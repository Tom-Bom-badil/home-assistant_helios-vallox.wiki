
  <br/>

## ✅ Step 1: Install the integration

At first, we need to add the integration to HA:

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tom-bom-badil&repository=home-assistant_helios-vallox&category=Integration)

<details>
<summary>Click here to show / hide the step-by-step guide</summary>

  <br/>

  - Most simple way is by pressing _Ctrl_ and clicking the button above<br/>(_OR open HACS manually, filter for 'helios' and select the Helios/Vallox integration_),
  - click the three-dot menu on the top-right, choose 'Update information',
  - click that three-dot menu again and choose '(re)Download',
  - the integration will now be installed in HA (you only need to restart HA if asked to do so).

</details>

<br/><br/>

## ✅ Step 2: Add your ventilation device(s) to the integration

In this step we will activate the integration and add our ventilation(s). Unfortunately, most RS485 adapters do not provide auto-discovery features, so we need to do this manually:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=helios_vallox_ventilation)

<details>
<summary>Click here to show / hide the step-by-step guide</summary>

  <br/>
  
  - Most simple way is by pressing _Ctrl_ and clicking the button above<br/>(_OR go to 'Settings' → 'Devices and Services' → '+ Add integration' button → Filter for 'helios' → Click the `Helios/Vallox` integration_),<br/><br/>
  
  - The config flow will guide you now through the setup:<br/><br/>
    - **Setup step 1:**<br/><img width="600px" src="images/v2026-10/new_flow_step1.png" /><br/>Specify how to connect to the device - a test read will be performed.<br/><br/>
  
    - **Setup Step 2:**<br/><img width="600px" src="images/v2026-10/new_flow_step2.png" /><br/>The entities of the ventilation device will all start with the same prefix; you can specify that prefix here (e.g. just `KWL`, or `Vent Apartment 1`, `Vent Apartment 2`). If you name it e.g. `KWL`, all entities will start like `sensor.kwl_...`, `switch.kwl_...` for easy filtering. Default prefix is `ventilation`.<br/><br/>The second field is optional and enables you to pick a model - this is only needed for prefilling the next step.<br/><br/>
  
    - **Setup Step 3:**<br/><img width="600px" alt="image1" src="images/v2026-10/new_flow_step3.png" /><br/>These values are needed for proper calculations of current air volume, current power consumption etc etc. If you don't know the exact values for your device (they are stated in the texts and the diagrams in your user manual), leave the default values shown here, and adjust them anytime later in `Settings > Devices and Services`.<br/><br/>

    - **Setup Step 4:**<br/><img width="600px" src="images/v2026-10/new_flow_step4.png" /><br/>These values are needed for proper calculation of the required minimum airflows for different scenarios (according to the German DIN 1946-6 / Norm for the proper planning of house ventilation devices; see Wiki Appendix).
  
    - **Step 2.5:**<br/><img width="600px" src="images/v2026-10/new_flow_step5.png" /><br/>HA pops up this window after successful installation of _any_ device (not just a ventilation). You can assign a name again for the device (use the same as in the steps before, or choose a different one - as you like). Look at these two pictures to see the difference:<br/><br/>`Settings > Devices and Service > Helios/Vallox`:<br/><img width="100%" src="images/beta_v2026-06/names_vs_ids_1.png" /><br/><br/>`Settings > Developer Tools` (filtered for 'kwl'):<br/><img width="100%" src="images/beta_v2026-06/names_vs_ids_2.png" /><br/>

</details>

<br/>
The integration is now ready-to-use. The following steps are optional.

<br/><br/>

## ✅ Step 3 (optional): The "Example dashboard"

> [!IMPORTANT]
> The following steps are only for users who want to install the example dashboard. Please note that as of now (December 2026) there is no known way how to make HA fully 'auto-install' pre-made dashboard code, so you will need to copy/paste and keep the code updated manually.

The example dashboard will provide you widgets that display the performance of your ventilation and a handy, fully interactive soft-remote control, e.g. for controlling the ventilation from your smartphone, available in 12 local languages. The entire view is made of single elements, so feel free to edit / add / delete it to your liking.

<details>
<summary><b>3a: Preparations</b> <small>(click here to show / hide the required dashboard cards)</small></summary>

  <br/>

I'm a big fan of running a minimalistic set of add-ons in HA. But some just cannot be avoided. The following add-on's/cards are used by the example dashboard:<br/>

- the famous [button-card](https://github.com/custom-cards/button-card) by Rom Rider (which I am using in all my projects)<br/>[![Open on Marketplace.](https://my.home-assistant.io/badges/marketplace_browse.svg)](https://my.home-assistant.io/redirect/marketplace_browse/?search=button-card)
- the mighty [card-mod](https://github.com/thomasloven/lovelace-card-mod) by Thomas Loven (also a default in all my projects)<br/>[![Open on Marketplace.](https://my.home-assistant.io/badges/marketplace_browse.svg)](https://my.home-assistant.io/redirect/marketplace_browse/?search=card-mod)
- the wonderful [plotly graph card](https://github.com/dbuezas/lovelace-plotly-graph-card) by David Buezas (all my HA plots are made with this awesome card)<br/>[![Open on Marketplace.](https://my.home-assistant.io/badges/marketplace_browse.svg)](https://my.home-assistant.io/redirect/marketplace_browse/?search=plotly-graph-card)

All three are installable by HA Marketplace (just click those buttons above), so installation is quick and should proceed without any hassle. And as its all frontend cards, there will be no restart required after installation (maybe a page reload by using Ctrl+F5).

</details>

<br/>

<details>

  <br/>

  <summary><b>3b: The button-card templates</b> <small>(click here for the step-by-step guide)</small></summary>

  The dashboard is using the templating features of `button-card`, so similar looking screen elements (like fan speed buttons 1..8) don't have to be defined separately again and again. Instead, the design and behaviour is read from a single template, where it is defined once.

  Note that templates are dashboard-specific; you need to add them to exactly the dashboard where the 'Example Page' is supposed to appear.

  Starting in v2026.12.2, templates are rolled out and updated automatically along with the integration - no need anymore to copy/paste hundreds of lines of code and update them by hand. Therefore, installing templates is now a 1-time procedure (before you had to do this every time after updates):

  <br/>

  - Point your mouse to the code below and use the button to the right to copy the code to your clipboard
    ```yaml
      button_card_templates_url:
        - /local/community/helios_vallox_ventilation/button_card_templates.yaml
    ```
  - Head back to Home Assistant and open the dashboard where the view is supposed to appear as a page
  - Click the pencil ✎ top-right of the screen for edit mode, then choose `RAW configuration editor` from the 3-dots menu that will appear.
  - [**Only if you update from older versions, not for fresh installs: Delete the old code**]<br/>In the YAML, select all lines that belong to `button_card_templates:` (including that line).<br/>Make sure you select carefully, and only what belongs to this key / is indented exactly underneath it!<br/>Delete the lines containing the old templates, as they are no longer needed.

  - Go to the end of the file and add a new, empty line; make sure the line is _NOT_ indented, your cursor must be to the `|←` outer left),
  - Paste the copied code from your clipboard into the empty line,
  - Save, done (nothing obvious will happen, as the templates are not being used yet).

  <br/>

  > **For advanced users:** If you feel the need to edit the templates or work with your own copy, you can find it in `button_card_templates.yaml`, residing with all other dashboard elements of this integration in `/config/www/community/helios_vallox_ventilation`.<br/>Note that the templates may be overwritten by integration updates (I am still further developing it here on my end), so copy your own version to a file different than `button_card_templates.yaml`, and load that file instead from the dashboard YAML.

</details>

  <br/>

<details>

  <summary><b>3c: The dashboard view</b> <small>(click here for the step-by-step guide)</small></summary>

  <br/>

  You are almost set. All required files, pictures etc have already been auto-downloaded along with the integration. But we still need to add the dashboard view itself:

  > [!NOTE]
  > **If you are updating** from an earlier versions of the dashboard, it is the recommended procedure to first install to a new (second) page/view as per below. Once done and that one is working fine, go ahead and delete the old page/view by clicking the pencil next to the tab with the 'old' views name and choosing `Delete view` at the bottom-left of the window that is appearing).

  <br/>

  - Open the [example dashboard's YAML](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/custom_components/helios_vallox_ventilation/frontend/example_dashboard_code.yaml) on Github; choose `Copy raw file` from the buttons to the top-right of the code:<br/><img src="images/copy_raw_file.png" />
  - Head back to Home Assistant and open the dashboard where the view is supposed to appear as a page (reminder: this dashboard MUST contain the import of the templates from step 2, as templates are dashboard-specific),
  - Click the pencil ✎ top-right for edit mode,
  - Add a new view by using the `+` button,
  - Click the 3-dots menu top-right of the view creation window that came up, choose "Edit in YAML",
  - Delete _ALL_ auto-created YAML lines (usually it's one line only) - the code in the editor must be empty,

  - Paste the copied code into the HA page/view YAML, save, done.
  - You may have to refresh the view multiple times, or even clear/hard reload page cache to make all changes appear.



</details>

<br/>

<img width=100% src="images/dashboard.png" />

<br/>

<img width=100% src="images/mobile-dashboard.png" />
