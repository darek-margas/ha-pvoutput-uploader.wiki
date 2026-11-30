# Mapping your sensors

Every PVOutput field can be used once per site. **Add field** lists only fields still
free, and only those your account can send: extended (v7-v12) and battery (b1-b6)
fields need a [donor account](https://pvoutput.org/donate.jsp).

## The fields

| Field | Meaning | Sent as |
|---|---|---|
| v1 / v3 | Energy generation / consumption | Wh since local midnight, from an energy sensor (lifetime or daily counters both work) |
| v2 / v4 | Power generation / consumption | W, average or last value |
| v5 | Temperature | °C |
| v6 | Voltage | V |
| v7-v12 | Extended (donor) | average, last value, or energy since midnight, in your own unit |
| b1 | Battery power (donor), **mandatory for battery data** | W (+ charging, − discharging) |
| b2 | Battery state of charge (donor) | % |
| b3 | Battery size (donor) | Wh |
| b4 / b5 | Battery lifetime charge / discharge (donor) | Wh |
| b6 | Battery state (donor) | 0 Invalid, 1 Standby, 2 Thermal management, 3 Enabled, 4 Fault, 5-9 user defined |

## Value per interval

The log always holds 5-minute values. For an upload interval of 10 or 15 minutes, the
5-minute values of the interval are combined:

- **Average**: power, temperature, voltage.
- **Last value**: states and slowly changing values (state of charge, battery state).
- **Energy since midnight**: energy counters. Any counter works, lifetime or daily,
  kWh or Wh: the integration works out the energy since local midnight itself.

## Units

Sensors with a unit are converted: kWh to Wh, kW to W, °F to °C and so on. For a
sensor **without** a unit, enter its real unit under **Source / custom unit** (e.g. kW
or °F). It is used for the conversion, not as a label. Fixed values are entered in
PVOutput's unit. Extended fields (v7-v12) have no fixed unit: the unit you enter is
what PVOutput shows.

Changing a unit affects new values only; history already in the log keeps what was
recorded.

## Battery fields

**b1 (battery power) is mandatory.** PVOutput ignores b2-b6 in a status without b1, so:

- b2-b6 are offered only once b1 is configured,
- b1 cannot be removed while other battery fields remain,
- without b1 set to Send, the other battery fields are not sent (their field sensors
  say why).

Battery fields go in the same batches as all other fields, 100 statuses per request on
a donor account, **if b6 is configured**. PVOutput documents them only for single
statuses; its batch service stores them only from a status with a b6 value, and
without one answers "added" and drops them all. A status with battery values and no
b6 is therefore sent on its own, one request each: fine for live statuses, slow for a
backlog. A fixed b6 (**3 Enabled**) is enough to keep battery history in batches.

### b6 when the battery does not report a state

Many battery monitors have no state, but it can be worked out. See
[Recipes → Battery state from a Victron SmartShunt](Recipes#battery-state-from-a-victron-smartshunt).

## Fixed values

A fixed value is sent with every status and never sends a status on its own. Good for
`b3` battery size, or a constant extended field. For `b6`, the state is picked from a
list.

## Changing or removing fields

- **Edit field**: sensor, name, unit, value per interval.
- **Remove fields**: removed fields stop being recorded and sent; what was recorded
  stays in the log.
- Whether a field is sent: see [Field modes](Field-modes).
