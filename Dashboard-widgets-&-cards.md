
** Page under finalization for release of v2025.06.1 **<br/>
** SOME FEATURES ARE STILL EXPERIMENTAL!!!!**

![image](https://github.com/user-attachments/assets/129238aa-fe6c-412a-8229-b48b1033aa7e)

I am currently working on various custom cards. Some are just for fun (like gauges), but some implement a full replcaement for your remote control (over the years, I have been in contact with quite some people with a defect remote control board and/or broken display). The cards can be found in the [lovelace_cards directory](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/tree/main/www/helios_vallox_ventilation/lovelace_cards).

Important: Read the installation instructions carefully; some cards have special requirements or dependencies.

## Prerequisites

I am a big fan of running a minimalistic set of add-ons in my production HA, but some just cannot be avoided if you want to have a 'nice' dashboard. The following add-on's are used by below cards (all installable through HACS):

- button-card by Rom Rider,
- card-mod by Thomas Loven,
- plotly graph card by David Buezas.

I only have a very few more frontend add-on's in my production system, as I was able to solve almost any dashboard challenge with just those 3. But those are a 'must-have' for me. Please make sure you have installed them before proceeding with copying YAML of specific cards into your dashboard.

Before you start, also please make sure that you copy the media files from the repo into a folder accessible by Lovelace dashboards:

- all files from the [www/helios_vallox_Ventilation folder](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/tree/main/www/helios_vallox_ventilation)
need to go to
- your HA's `root/www/helios_vallox_ventilation` folder (which corresponds to /local/helio_vallox_ventilation within Lovelace).

Easiest wa is to download the repo as ZIP, or just do it one by one manually (it's just a few files).

## Card: Interactive remote control #1 (e.g. for use on smartphones)

In [card_remote_control.yaml](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/card_remote_control.yaml) you can find a simulated remote control. All buttons are fully functional - they are working like in the physical remote control at your wall. The card has been tested both in a 1/4 screen column of a `sections`dashboard on a PC (WQHD), and in the companion app on my cell phone.

![software remote control](https://github.com/user-attachments/assets/79e0a73b-646b-491b-b46b-0e59fcee6e00)

Installation:
- requires v2025.06.01+ up and running
- if you are planning to use the card on a PC display, the target column should have 1/4...1/3 of full page width
- make sure you have cardmod and button-card installed
- also make sure that you copied the following files into `<ha_root>/www/helios_vallox_ventilation`: <br/>[remote_control.png](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/remote_control.png) (background pic), [LED_on.png](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/LED_on.png) (green indicator light), [LED_off.png](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/LED_off.png) (grey indicator light)<br/>(easiest is to download the repo as a zip and just use the files inside that one)

- create a new card (of 'manual' type), copy/paste [the code](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/card_remote_control.yaml) into the YAML of that new card
- save and enjoy :)

_ToDo / note to self: In certain screen resolutions, the light green display background has some odd formatting (so it still needs some proper / different positioning, possibly through plain margin-left / margin-right in %)._

## Card: Interactive remote control #2 (e.g. for use on smartphones)

The [card_remote_fanspeed.yaml](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/card_remote_fanspeed.yaml) is for (quick-)switching the ventilation level, and also implements an easy-to-use boost air control. If you put it underneath your normal remote control (see above), you can have the full control of your ventilation device incl. boost air on your mobile phone.

![remote control 2](https://github.com/user-attachments/assets/e96373f0-8428-4638-b957-04439f19f22a)

Installation
- _Note: This is a 2-step installation as we are using macros for the buttons - this will save us almost 300 lines of redundant code for the 8 buttons!_
- requires v2025.06.01+ up and running
- make sure you have cardmod and button-card installed (e.g. through HACS),
- go to your dashboard and the page you want to insert the card, click the 3 dots on the outermost top right, choose YAML editing **_(watch out, important: we are not editing the PAGE, but the entire DASHBOARD here, so be careful!!!)_**
- line 1 is your dashboard name - this needs to be kept; click to the end of line 1 and press < Enter > for a new, empty line 2
- copy/paste the code of [templates_for_buttons.yaml](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/templates_for_buttons.yaml) here; your code should look as follows (it is important that the rest of the YAML remains unchanged, or you risk breaking your dashboard!):<br/><br/>![image](https://github.com/user-attachments/assets/d6685641-0a33-4c1d-b3f2-a3f633c4977e)<br/>
- create a new card (of 'manual' type), copy/paste [the code](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/card_remote_fanspeed.yaml) into the YAML of that new card
- save and enjoy :).

## Card: Gauges

The file [card_all_gauges.yaml](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/card_all_gauges.yaml) contains a set of standard HA/Lovelace gauges. There is only one specific note: If you are planning to use the 'Air exchange' gauge with the semi-gradient, this requires some extra work (see below).

![image](https://github.com/user-attachments/assets/2ee7939e-2ce1-4071-8d5a-17ce1d951791)

To install, just create a new custom card on your dashboard, switch to YAML editing, and copy/paste the code into the editor.

### Special treatment for air exchange gauge

![image](https://github.com/user-attachments/assets/f110379d-4c1f-4d32-a07b-e31d3fc4ac4f)

The numbers used for color scaling inside the gauge are for my Helios EC 300 Pro and my specific house area. I have been desparetly searching for a HA gauge with proper gradients, but didn't find any, so I had to build something by hand. I found the following tool very useful for that: [https://ha.labtool.pl/en.lims](https://ha.labtool.pl/en.lims?e=JmZjQ1M2EiLCJmZWQ3MDkiLCI0NGEwNDciLCJmZWQ3MDkiLCJmNzg2M2IiLCJmZjAwMDAiXSwic3RlcHMiOlsxMCwxMCwxMCwxMCwxMF0sInJhbmdlIjpbIjAiLCI0OSIsIjExNCIsIjE2NCIsIjE4OCIsIjM2MCJdfQ). For the specific numbers for your house and ventilation, see the 'Required air exchange' card below.

_ToDo / note to self: The brand new [Gauge Card Pro](https://github.com/benjamin-dcs/gauge-card-pro) looks very promising as replacement for the standard gauge. Will keep an eye on it._

## Card: Required air exchange

[This card](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/card_required_airflows.yaml) gives you the necessary airflow for certain conditions as defined by DIN1946-6 (explanations see [here](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/wiki/The-DIN-1946%E2%80%906-norm) further down on the Wiki):

![image](https://github.com/user-attachments/assets/047d0cb0-7ed2-4a7f-9636-60cffbf10c33)

To install, add a new card of type _MARKDOWN_ and copy/paste the code into it. Basis for the numbers are the values you have entered in `secrets.yaml`for your house and ventilation system, and the calculation templates in [`user_conf.yaml`](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/e77568c7ae346be4c98e69a5db45efc7db410869/custom_components/helios_vallox_ventilation/user_conf.yaml#L91).

## Card: Temperatures

This card was developed in the early days while playing around with numbers and formulas. It provides a plain status view on your ventilation:

![image](https://github.com/user-attachments/assets/bf9c7883-a992-42ad-8e2c-5ac5df46c5ed)

To install, please a 'picture elements' card (or just 'custom' card, doesnt matter), switch to YAML and copy/paste [the code](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/card_temperatures.yaml) there. Make sure you have copied the [background picture](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/airflow.png) before into (see notes on prerequisites on top of this document).

## Card: Plots

These plots provide a graphical overview on your device for the last 7 days. Plotly can do much more and even link the 3 charts together; so far I included only a very few options and possibilities. Feel free to amend and adjust as needed.

![image](https://github.com/user-attachments/assets/4532a8a2-802a-42fa-bb5d-1f2e844d6f2a)

Installation:
- make sure you have plotly-graph installed through HACS
- depending on your use case, the destination block on the dashboard should have 50% of the a page width or more (recommended; but it will scale down anyways)
- make a new card of type 'custom', switch to YAML editing
- copy/paste [the code](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/card_all_plots.yaml)

## Copying the entire demo page at once

If you want to copy the entire demo page in one go, you can do so:

![image](https://github.com/user-attachments/assets/7a3ad899-86ed-4539-ab62-8a9c3b7df5ab)

- make sure you have read the pre-requisites and installed all requirements
- install the macros / button templates:
  - go to your dashboard where you want to insert the page lateron, click the 3 dots on the outermost top right, choose YAML editing **_(watch out, important: we are not editing the PAGE, but the entire DASHBOARD here, so be careful!!!)_**
  - line 1 is your dashboard name - this needs to be kept; click to the end of line 1 and press < Enter > for a new, empty line 2
  - copy/paste the code of [templates_for_buttons.yaml](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/templates_for_buttons.yaml) here; your code should look as follows (it is important that the rest of the YAML remains unchanged, or you risk breaking your dashboard!):<br/><br/>![image](https://github.com/user-attachments/assets/d6685641-0a33-4c1d-b3f2-a3f633c4977e)<br/>
- create the page:
  - make a new page, top right in the creation window choose to view it in YAML
  - copy/paste the [code of the entire page](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/www/helios_vallox_ventilation/lovelace_cards/entire_page.yaml) and save the YAML
- you can now edit and modify the entire page and all single elements as you like it.

Enjoy! :)