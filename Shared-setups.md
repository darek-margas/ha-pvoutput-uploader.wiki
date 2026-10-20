# Shared setups

Ready-made field mappings for inverter, battery and energy-monitor integrations. Paste
one into **Configure → Import configuration** instead of mapping every sensor by hand.
No setup contains an API key or system ID: an export never does.

Setups live in two places:

- **[`setups/` in the repository](https://github.com/darek-margas/ha-pvoutput-uploader/tree/main/setups)**:
  added by pull request and checked by the tests, so they always import cleanly.
- **This page**: anyone can add one directly. Quicker to share; checked only by the
  person who posts it.

## Setups in the repository

| Integration | Hardware | File |
|---|---|---|
| [Sigenergy Local Modbus](https://github.com/TypQxQ/Sigenergy-Local-Modbus) (TypQxQ) | Sigenergy SigenStor | [`sigenergy-modbus.yaml`](https://github.com/darek-margas/ha-pvoutput-uploader/blob/main/setups/sigenergy-modbus.yaml) |

Open the file, use **Raw** to copy it, and paste it into **Import configuration**.

## Using a setup

1. Copy the YAML of your integration below (or from `setups/`).
2. **Settings → Devices & services → PVOutput Uploader → Configure → Import
   configuration**, paste it, and choose:
   - *Add the fields not configured yet* keeps what you have and adds the rest;
     *Replace all fields* starts from the setup.
   - *Also take its settings* only if you want the setup's upload interval and history
     settings too.
3. Sensors with other names on your installation are listed on the next screen: pick
   yours for each. A field left empty is skipped.
4. Check the device page: each field sensor shows its source and unit.

Extended (v7-v12) and battery (b1-b6) fields need a PVOutput donor account.

## Sharing yours

1. **Configure → Export configuration**, copy the YAML.
2. Add a section below: the integration (with a link) and its version, the hardware, and
   anything to know (sensors to enable, units, donor-only fields). Leave `settings:` out
   unless they matter.
3. Or open a pull request adding `setups/<integration>-<variant>.yaml`.

Prefer the integration's default entity IDs, so most sensors are found without picking.
See [Mapping your sensors](Mapping-your-sensors) for what each field expects.

---

## Example: hybrid inverter with a battery

A template showing the format; replace the entity IDs with your integration's.

```yaml
pvoutput_uploader: 1
fields:
  - field: v1
    sensor: sensor.inverter_pv_energy_today
    name: Energy Generation
    value_per_interval: energy_today
  - field: v2
    sensor: sensor.inverter_pv_power
    name: Power Generation
  - field: v3
    sensor: sensor.inverter_load_energy_today
    name: Energy Consumption
    value_per_interval: energy_today
  - field: v4
    sensor: sensor.inverter_load_power
    name: Power Consumption
  - field: v6
    sensor: sensor.inverter_grid_voltage
    name: Voltage
  - field: b1
    sensor: sensor.battery_power
    name: Battery Power
  - field: b2
    sensor: sensor.battery_state_of_charge
    name: Battery State of Charge
    value_per_interval: last
  - field: b3
    constant: 10000
    name: Battery Size
```

<!--
Add your setup below, in this shape:

## <Integration name> (<variant, e.g. Modbus or MQTT>)

Integration: <link>, version <x.y>
Hardware: <models>
Notes: <sensors to enable, units, donor-only fields>

```yaml
<paste from Export configuration>
```
-->
