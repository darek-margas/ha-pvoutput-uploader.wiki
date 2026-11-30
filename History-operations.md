# History operations

This is what the integration is really for. Sending the current reading to PVOutput is
easy; a `rest_command` automation does that. What is hard is **history**: the readings
that never made it, the days before you started, the fields you add later, the data
PVOutput holds that Home Assistant does not. This page shows every way history moves,
in both directions.

```mermaid
flowchart LR
    S[Home Assistant sensors] -->|every minute| L[(History log<br/>5-minute rows, 91 days)]
    R[Recorder states<br/>~10 days] -->|Import history| L
    T[Long-term statistics<br/>forever, hourly] -->|Import history| L
    L -->|live, backlog, reupload<br/>statuses| P[(PVOutput)]
    L -->|days too old<br/>daily totals| P
    P -->|Download history,<br/>daily download| A[(Hourly archive)]
    A -->|external statistics| E[PVOutput history<br/>statistics]
    A -->|past of| D[from PVOutput<br/>sensors]
    P -->|live reads| D
```

## Into PVOutput

### 1. Nothing is lost: the backlog

Every 5-minute value goes into the integration's own **history log** first, and is sent
from there. A status only counts as sent when PVOutput confirms it. So when uploads
stop, for any reason (PVOutput down, network out, hourly limit, uploading switched off,
the integration reloading), nothing is lost: the backlog goes out, oldest first, as
soon as it can, without you doing anything.

A plain automation sends what the sensor says *now*. If that call fails, the reading is
gone.

### 2. Catch-up after the integration was off

When the integration was not running (disabled, broken, being reinstalled), it reads
the missed time back from Home Assistant's **recorder** when it starts, with full
5-minute detail, about two days of history per minute, and sends it. Nothing to click.

### 3. Days before you installed it: Import history

**Configure → Import history from Home Assistant** fills the log for any past period,
and with *Send to PVOutput* on, uploads it:

- **5-minute detail** from recorded states, for as long as the recorder keeps them,
- **hourly long-term statistics** for anything older, back as far as Home Assistant
  has them (forever, for sensors with a `state_class`).

So a year of solar history already sitting in Home Assistant's statistics can reach
PVOutput: recent days as statuses, older days as daily totals. The log deletes rows
older than **Configure → Settings → Keep history for** (91 days by default) once a
day, imported ones too, so for anything older raise it first (up to 3650 days), then
import and send.

### 4. Send any period again: Reupload history

**Configure → Reupload history** sends any period of the log again, like the IoTaWatt
firmware's PVOutput reload:

- **since the first unsent status**: everything waiting, rejected or too old,
- **from a date and time** you choose.

Days inside PVOutput's status window (14 days, 90 for donors) go as statuses; older
days as **daily totals** (generation, consumption, peak power, min/max temperature).

### 5. Fields added later, back-filled

A new field does not have to start from today:

- Add it as **Record only** and it builds up history in the log without being sent.
  When you are happy with it, set it to Send and reupload: PVOutput gets its history.
- Or keep it passive and tick it under **Also send passive fields** for one reupload
  or import: it is sent **for that period only**, while live statuses keep it off.
  Each reupload or import keeps its own choice for its own period.
- A field that is only in Home Assistant's statistics (e.g. a temperature sensor
  added last month) can be imported with **Import history**, and sent with it.

PVOutput merges fields into the statuses it already has, so adding temperature to last
month does not disturb the energy another uploader sent.

### 6. Fast enough to be practical

Statuses go 100 per request on a donor account, **battery fields included** when b6
is configured (PVOutput's batch service keeps battery values only from a status with a
b6 value; without b6 each battery status goes on its own). Three weeks of 5-minute statuses with battery data take about 61 requests,
which is minutes, not days. The hourly limit is shared so that history never delays
live statuses; see [Rate limits](Rate-limits).

## Out of PVOutput, into Home Assistant

### 7. PVOutput's history as Home Assistant statistics

PVOutput keeps your statuses for a long time; over a year was seen on a donor account.
The integration reads them back, a whole day per request, and keeps **every column**
(v1-v12, normalised output) as hourly **long-term statistics** in Home Assistant:

- energy as exact hourly totals, ready for the **Energy dashboard**,
- power, temperature and voltage as hourly mean, min and max, so peaks still show.

This includes data **this integration never sent**: values from IoTaWatt, an inverter's
own uploader, or years before Home Assistant existed in your house.

### 8. It keeps itself current

The **Daily history download** switch (on by default) adds yesterday every day, and
re-reads the two days before it, so statuses that reached PVOutput late (an outage
being caught up, a reupload) replace what was read first. Missed days are caught up.

### 9. Backfill in one go: Download history

**Configure → Download history from PVOutput**, with From and To. It first finds out how
far back PVOutput has detail and tells you if part of the range has none, then reads the
days in the background, at the pace the hourly limit allows, with a progress sensor.

### PVOutput as an offsite backup

Everything sent to PVOutput stays there, outside your house. Move to a new Home
Assistant installation, or lose its database, and **Download history from PVOutput**
brings years of energy history back into statistics and the Energy dashboard. Together
with **Export configuration** (the field mappings, without the API key), a new
installation is back where it was: import the configuration, download the history.

### 10. A live sensor with a full past

Set a field to **Download** and you get a live *from PVOutput* sensor. Its statistics
are filled from the downloaded history for the time before the sensor existed, lined up
so the Energy dashboard shows one continuous series with no jump. A sensor created
today shows last year.

## Why this cannot be done otherwise

| Need | `rest_command` automation | Home Assistant's PVOutput integration | This integration |
|---|---|---|---|
| Send the current reading | yes | no (read only) | yes |
| Nothing lost when PVOutput or the network is down | no | — | yes, history log |
| Catch up after Home Assistant or the integration was off | no | — | yes, from the recorder |
| Upload days before installing | no | — | yes, from recorder and statistics |
| Send any period again | no | — | yes, statuses or daily totals |
| Add a field later and back-fill it | no | — | yes, per period |
| Battery fields in batches | no | — | yes |
| Read PVOutput's current values | possible with a REST sensor | yes, a fixed set | yes, any field v1-v12 |
| Read PVOutput's **history** into Home Assistant | no | no | yes, all columns, hourly statistics |
| Give a new sensor its past | no | no | yes |

Home Assistant itself has no way to write past values into a sensor's history graph,
and its recorder keeps states for days, not years. The only way past data gets into
Home Assistant is as hourly long-term statistics, imported by an integration. That is
what this one does, from PVOutput.

## What the limits are

- **PVOutput accepts statuses** for the last 14 days (90 for donors). Older days can be
  sent as **daily totals** only.
- **The history log keeps** 91 days by default (*Keep history for*, up to 3650). Only
  what is in the log can be sent or sent again.
- **Home Assistant accepts past data** as **hourly** statistics only. Recent detail is
  in the download sensors' own history.
- **What was never recorded** cannot be invented: an unavailable sensor leaves a gap;
  an energy counter that kept counting is caught up in total.
- **Hours without statuses** in PVOutput share their energy evenly; the day's total
  stays exact.

## Where to go next

- [No gaps: how recovery works](No-gaps-how-recovery-works): the backlog in detail
- [Reupload and import](Reupload-and-import): both forms and their actions
- [PVOutput history in Home Assistant](PVOutput-history-in-Home-Assistant): the archive in detail
- [Recipes](Recipes): IoTaWatt alongside, statistics cards
