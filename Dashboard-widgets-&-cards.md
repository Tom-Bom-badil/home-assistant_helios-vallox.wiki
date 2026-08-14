
This page explains how to install the 'Example Dashboard' (aka pre-made Dashboard).

The example dashboard automatically detects the language selected in Home Assistant and uses the matching localised labels where available. English is used as fallback if the selected language is not supported. Currently, the following languages are implemented:
 
🇨🇿 Czech (`cs`), 🇩🇰 Danish (`da`), 🇩🇪 German (`de`), 🇬🇧 English (`en`), 🇪🇸 Spanish (`es`), 🇫🇮 Finnish (`fi`), 🇫🇷 French (`fr`), 🇳🇴 Norwegian Bokmål (`nb`), 🇳🇱 Dutch (`nl`), 🇵🇱 Polish (`pl`), 
🇸🇰 Slovak (`sk`), 🇸🇪 Swedish (`sv`).


##  📝 Installing the example dashbord

Unfortunately, neither HA nor HACS offer to install dashboards or even single pages automatically on a mouse click.
You will have to run through 4 main steps to get your own copy of the example dashboard:

- check if you have all required 3rd party components installed (button-card, plotly-card, card_mod),
- put the background pictures into the right place where the Lovelace dashboard can find it,
- create a new dashboard page and copy/paste the page content (this will bring first results - with errors),
- edit the dashboard in RAW mode and copy/paste the button-card templates used by the example dashboard.

<br/><img width=100% alt="pic2" src="https://github.com/user-attachments/assets/73d53c99-5a01-43ab-8190-f305bbff503c" />

<br/><br/>

## ✅ Step 1: Check / install HA add-on's and cards

I'm a big fan of running a minimalistic set of add-ons in HA. But some just cannot be avoided. The following add-on's/cards are used by the example dashboard:

- the famous [button-card](https://github.com/custom-cards/button-card) by Rom Rider (which I am using in all my projects),
- the mighty [card-mod](https://github.com/thomasloven/lovelace-card-mod) by Thomas Loven (also a default in all my projects),
- the wonderful [plotly-graph](https://github.com/dbuezas/lovelace-plotly-graph-card) card by David Buezas (all my HA plots are made with this awesome card).

All three are installable by HACS, so installation is quick and should proceed without any hassle. Just run HACS, filter for the name and install it.

<br/><br/>

## ✅ Step 2: Clone the background pictures

👉  All pictures need to go exactly into this destination folder: `/config/www/community/helios_vallox_ventilation`

Create the destination folder by hand, as it is not there by default. You can either use your HA editor and do it step-by-step, or use the following shell command: `mkdir -p /config/www/community/helios_vallox_ventilation`

Click [here](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/docs_and_snippets/helios_vallox-www-pictures.zip) to go to a zip file on Github that contains all pictures. Choose 'Download' from the '...' (=More file actions) menu on the top-right of the screen. Open the .zip and copy the files over to the destination folder you have created.

<br/><br/>

## ✅ Step 3: Copy / paste the page code

👉 **Pretty easy and straightforward:**
- copy all YAML code lines from [here](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/tree/main/docs_and_snippets/example_dashboard_page.yaml) to your clipboard (Click the code, Ctrl+A, Ctrl+C),
- go to your HA dashboard,
- click the pencil top-right for edit mode,
- click `+` to add a new view/page - DO NOT EDIT ANYTHING!,
- click the three-dots menu top-right of the view creation window, choose YAML editing,
- delete the automatically created code line
- paste the page YAML from the clipboard (Ctrl+V),
- save and close the view creation window,
- 🎉 _**Done**_ - enjoy your new page! (it will still show button-card errors, as the templates are not there yet). 🎉

<br/><br/>

## ✅ Step 4: Copy / paste the templates

<blockquote>
This is the only a bit more complex procedure, so make sure you follow the instructions carefully.
Make sure to paste the code to the right place, or you risk breaking your dashboard (no kidding)!
The good news: HA checks code before saving, so it's unlikely you can really break it, but error messages are still annoying.
</blockquote>

👉 **Step-by-step:**

- copy all YAML code lines from [here](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/tree/main/docs_and_snippets/dasboard_templates.yaml) to your clipboard (Click the code, Ctrl+A, Ctrl+C),
- navigate to the same HA dashboard where you have created the page in step 3,
- click the pencil symbol top-right of the screen to switch to edit mode again,
- now click the three dots (also top-right) and choose to edit the configuration in `RAW {}`,
- make a new, empty line 1 in the editor by pressing enter,
- paste the template YAML from the clipboard into line 1 (Ctrl+V),<br/>
<blockquote>
  ❗ If you have already used other button_card_templates before, you need<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to merge the code underneath the existing `button_card_templates:` section!<br/><br/>
  ❗ Some people with a single-page dashboard reported that they had<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to put the code at the _**END**_ of the dashboard YAML, instead of line 1.
</blockquote>

- click 'Save' and close the editor (if nothing obvious is happening, you have done it right).

<br/><br/>

🎉🎉🎉 Congratulations - you have installed the example dashboard. 🎉🎉🎉<br/>
Feel free to modify / copy / delete any of the cards, or add your own cards as needed.<br/>
If you have modifications that might be usful to thers, too - please create a discussion and `show off`!
<br/>
<br/>
**Enjoy! 😊**<br/>

