The integration implements a 'write service' that can be used to send values to registers, allowing you to control the ventilation and its parameters from within HA. The translation of values is performed automatically, along with a plausibility check for valid/writable registers and valid values:

- For switches, it will evaluate inputs such as 0/1, True/False, 'on'/'off', etc.
- For temperatures, it will convert the value in °C to the internally used format.
- For fan speeds, it will limit values to the range of 1 to 8.

A list of all registers can always be found in the [vent_conf.yaml](https://github.com/Tom-Bom-badil/home-assistant_helios-vallox/blob/main/custom_components/helios_vallox_ventilation/vent_conf.yaml). Please note that sensors with `state_class: "measurement"`, as well as `binary_sensors`, are read-only variables.

## Manually triggered actions

You can call the write service at any time from `Developer Tools → Services`. Simply specify the variable you want to write and its new value (for the variable name, omit the leading `sensor.ventilation_` of the full HA entity name and specify only its actual name as per `vent_conf.yaml`):

```yaml
action: helios_vallox_ventilation.write_value
data:
  variable: fanspeed
  value: 5
```

## Automatically triggered actions

In `Settings → Automations`, you can create automated actions for your ventilation system. The results will be stored either directly in your `configuration.yaml`, or in your `automation.yaml` file (depending on how much you have split up your HA configuration).

A typical automated action would look as follows - this example sets the fan speed to 3 every morning at 6 a.m. (please note that I always put the time in front of alias / description, so I can sort the overview for time-based triggers):

```yaml
- id: '1735475824637'
  alias: 06:00 set ventilation speed 3
  description: 06:00 set ventilation speed 3
  mode: single
  triggers:
  - trigger: time
    at: 06:00:00
  conditions: []
  actions:
  - action: helios_vallox_ventilation.write_value
    data:
      variable: fanspeed
      value: 3
```

Here a more advanced configuration, where the day of the week is also considered (this can also be set via  `Settings → Automations`):

```yaml
- id: '1735476089677'
  alias: 09:00 switch to basic ventilation (level 1, weekdays only)
  description: 09:00 switch to basic ventilation (level 1, weekdays only)
  mode: single
  triggers:
  - trigger: time
    at: 09:00:00
  conditions:
  - condition: time
    weekday:
    - mon
    - tue
    - wed
    - thu
    - fri
  actions:
  - action: helios_vallox_ventilation.write_value
    data:
      variable: fanspeed
      value: 1
```

I have been using this type of automation for more than 10 years now - it increases the fan speed when people are at home, and switches down to basic ventilation when they are usually away. Additionally, it boosts the fan to level 6 for 20 minutes twice every night (02:00 and 04:00), ensuring fresh air at night through unattended ventilation control. Convenient!

![image](https://github.com/user-attachments/assets/c8850836-a61f-4f58-8788-4ce8788c6b49)

Of course, more could be done here by using presence sensors, control of your heating devices when the ventilation is set to high speeds etc - but the basic principle will remain as shown above.