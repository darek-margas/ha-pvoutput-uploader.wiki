# No gaps: how recovery works

The integration does not send sensor states straight to PVOutput. Every minute it reads
the closed 5-minute slots of all configured sensors from Home Assistant's recorder into
its **own history log**, and uploads from that log. Anything not yet confirmed by
PVOutput stays there until it is.

## Where data lives

| | Holds | Kept | Used for |
|---|---|---|---|
| **History log** (`pvoutput_uploader_<system id>.db` in the config folder) | 5-minute values of every configured sensor | **91 days** by default | Everything sent and reuploaded |
| Home Assistant **recorder** | every state change | `purge_keep_days`, 10 days by default | Feeding the log, and catching up after a stop |
| **Long-term statistics** | hourly mean/min/max or energy | forever | Import history, for time the log never recorded |

The log is part of Home Assistant backups and survives removing and re-adding the
integration (it is named after the system ID).

## You do nothing when

| Disruption | What happens |
|---|---|
| PVOutput down, network error, timeout | Recording continues; the backlog goes oldest first once PVOutput answers. |
| Hourly request limit reached | Uploads pause until PVOutput's reset time, then continue. The pause survives restarts. |
| **Uploading** switched off | Recording continues; the backlog is sent when it is switched on. |
| PVOutput does not confirm a status | Only confirmed statuses count as sent; the rest are retried for two hours. |
| PVOutput rejects one value (e.g. power too high, generation at night) | The status is sent again without that value, counted as **Partly sent**, and stays unsent for a reupload. |
| Integration disabled, reloaded or reinstalled, for less time than the recorder keeps | On start, the log is filled from the recorder for the whole stop (about 2 days of history per minute) and the backlog is sent. |
| Home Assistant backup (the recorder's database is locked while it is copied) | Recording waits until the recorder has written everything it queued during the lock, then reads the period as usual. Uploads of what was already read carry on. |
| Home Assistant itself off | Nothing is recorded meanwhile. An energy counter that kept counting is caught up when it reports again; individual readings in between cannot be recreated. |

## You use the Configure menu when

| Situation | Action |
|---|---|
| PVOutput rejected statuses (**Rejected samples**, **Partly sent samples**) | Fix the cause, then **Reupload history → since the first unsent status** |
| PVOutput rejected a daily total (**Rejected daily outputs**) | **Reupload history** for that day, as daily totals |
| A period should be sent again (a field set to Send, PVOutput data edited) | **Reupload history → from a date and time** |
| The integration was off longer than the recorder keeps states | **Import history from Home Assistant** (fills the rest from hourly statistics) |
| PVOutput should have the time before you installed | **Import history** with *Send to PVOutput* on |

**Samples waiting**, **Rejected samples** and **Daily outputs waiting** show what is
outstanding at any time.

## PVOutput's own limit

PVOutput accepts statuses only for the last **14 days** (**90** for donors). A backlog
older than that stays in the log; send it as daily totals with **Reupload history**, or
turn on **Daily output fallback** in Settings to do that automatically. Daily totals
replace the day's totals in PVOutput, which is why the fallback is off by default.

## Covering longer stops

How long the integration can be stopped and still catch up with full 5-minute detail
is decided by the recorder, not by this integration:

```yaml
recorder:
  purge_keep_days: 20
```

This makes Home Assistant's database bigger for all entities. Sensors with a
`state_class` also have long-term statistics forever, which Import history uses for
anything older (hourly only). To give a sensor statistics from now on:

```yaml
homeassistant:
  customize:
    sensor.outside_temperature:
      state_class: measurement
```

## Unavailable sensors

An unavailable sensor leaves a gap in the log, not a made-up value: no average, no last
value, and no energy for a slot with no counter reading. Energy is counted when the
counter reports again, so daily energy still adds up.
