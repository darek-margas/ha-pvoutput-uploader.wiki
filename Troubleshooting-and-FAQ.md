# Troubleshooting and FAQ

## Debug logging

Every PVOutput request and answer is logged at debug level:

```yaml
logger:
  logs:
    custom_components.pvoutput_uploader: debug
```

Turn it off again afterwards; it is verbose.

## Values

**Normalised output from PVOutput shows Unknown.**
PVOutput only returns it while the system generates; at night it sends no value, and
the sensor shows that as unknown rather than 0.

**A download sensor shows Unknown.**
PVOutput has no value for it in the latest status, or there is no status yet today
(just after midnight). A v7-v12 field on a standard account says
`not_downloaded_because: needs a PVOutput donor account`.

**A download sensor is Unavailable.**
Reads have failed for three upload intervals (PVOutput or the network down, the hourly
limit, or the **Downloading** switch off). Check **Last error** and
**Requests left this hour**.

**Last upload is not shown.**
It appears only while at least one field can be uploaded (Send or Record only with a
sensor or fixed value). A download-only site has **Last download** instead.

**Temperatures in PVOutput are whole degrees.**
PVOutput stores what it was sent. Check the other uploader, if any, and the field's
source sensor.

## Uploads

**Rejected samples is not 0.**
**Last error** shows PVOutput's reason. Common ones: power or energy above what the
system size allows, generation at night, a value in the wrong unit. Fix the source or
the unit, then **Reupload history → since the first unsent status**.

**Partly sent samples is not 0.**
PVOutput refused one value; the rest of each status was sent. Fix the cause and
reupload since the first unsent status to add the missing value.

**Nothing is being sent.**
Check, in order: the **Uploading** switch, **Rate limit pause until**, **Last error**,
and that the fields' select is on **Send**. A field sensor whose
`configured_to_send` is false says why in `not_configured_to_send_because`.

**Some values missing for a few slots around the nightly backup (before 0.1.10b2).**
While Home Assistant makes a backup it locks the recorder's database; a 4 GB backup held
it for about 25 minutes. Reads wait for the lock, and the first read after it ran while
the recorder was still writing the states it had queued, so a few slots were built from
incomplete history (seen: battery values missing at 05:00 and 05:05 after a 04:45 backup).
0.1.10b2 waits for the recorder to catch up. To repair slots already sent, rebuild them
from the recorder (within its keep days, 10 by default): **Configure → Import history from
Home Assistant** for that period, with *Replace recorded values* and *Send to PVOutput*
on. **Reupload history** alone resends the stored values, so it would not add the
missing ones.

**Battery fields are not sent.**
b1 must be configured and set to Send; PVOutput ignores b2-b6 without it.

**A status holding only temperature or voltage is retried.**
PVOutput needs one of v1-v4. If another uploader sends those, this integration waits up
to two hours for it.

## Account

**I became a donor but v7-v12 and b1-b6 are not offered.**
Donor status is read when the integration loads. Reload it, or choose **Donor** under
**Configure → Settings → Account type**.

**I stopped being a donor.**
Donor-only fields stay configured but are not sent or downloaded; their sensors say
why. Statuses can then be sent only 14 days back.

## History

**Import history filled less than expected.**
Recorded states exist only for the recorder's `purge_keep_days` (10 by default);
older time comes from long-term statistics, which exist only for sensors with a
`state_class`. See [No gaps: how recovery works](No-gaps-how-recovery-works).

**Download history says PVOutput has no statuses for the start.**
PVOutput has no detail for those days (the system did not exist, or nothing was sent).
Only the part with detail is downloaded.

**Where are the PVOutput history statistics?**
They have no entity. Use a statistics graph card or **Developer tools → Statistics**
and search for *(PVOutput history)*.

## Reporting a problem

Open an [issue](https://github.com/darek-margas/ha-pvoutput-uploader/issues) with the
version, what you expected, the diagnostic sensors' values, and the debug log around the
problem. **Remove your API key** from anything you paste.
