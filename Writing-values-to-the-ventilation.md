(coming soon)

```yaml
- id: '1735475824637'
  alias: KWL 06:00 Normal Lueften (Stufe 3)
  description: Stufe 3
  triggers:
  - trigger: time
    at: 06:00:00
  conditions: []
  actions:
  - action: helios_vallox_ventilation.write_value
    data:
      variable: fanspeed
      value: 3
  mode: single
- id: '1735476089677'
  alias: KWL 09:00 Grundlueftung (Stufe 1, nur wochentags)
  description: Stufe 1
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
  mode: single
```