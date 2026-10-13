# Reupload and import

Two tools for history: **Reupload** sends what is in the log again; **Import** fills
the log from Home Assistant first.

## Reupload history

**Configure → Reupload history**, or the `pvoutput_uploader.reupload` action. The form
shows what is waiting, rejected or too old, and the first unsent status.

Start from:

- **The first unsent status**: the oldest one waiting, rejected or too old
  (`since_failure: true`).
- **A date and time** (`start:`).

…up to an end (default now), sent as:

| Send as | What happens |
|---|---|
| Statuses where allowed, daily totals for older days (default) | Days in PVOutput's window (14 days, 90 for donors) as statuses, older days as daily outputs |
| Statuses only | Only days still in the window |
| Daily totals only | Generation, consumption, peak power, min/max temperature per day; replaces the day's totals in PVOutput |

Sending runs in the background at the pace the hourly limit allows. Three weeks of
5-minute statuses with battery fields (6,048) take about 61 requests on a donor account.

### Also send passive fields

Shown when the site has Record only fields, all ticked by default. The ticked fields
are sent too, **for this period only**; live statuses keep them off. Each reupload or
import keeps its own choice for its own period, also while an earlier one is still
sending; the newest choice wins where periods overlap. Donor-only fields still need a
donor account, and battery fields need b1 (set to Send, or ticked too).

### From an automation

```yaml
action: pvoutput_uploader.reupload
data:
  since_failure: true
```

```yaml
action: pvoutput_uploader.reupload
data:
  start: "2026-10-01 00:00:00"
  end: "2026-10-03 23:59:00"
  method: statuses
  passive_fields: [v7, b2]
```

With more than one site, add `config_entry_id` (pick the site in the action editor).

## Import history from Home Assistant

**Configure → Import history from Home Assistant**, or `pvoutput_uploader.import_from_recorder`.
Fills the log for a past period:

- **5-minute detail** where recorded states still exist (10 days by default),
- **hourly long-term statistics** for anything older (sensors with a `state_class`).

Values already in the log are kept unless *Replace recorded values* is on; missing
rows and missing fields of existing rows are filled. Where only hourly statistics
exist, the hour's energy minus what the log already holds is shared by the missing
slots, so the hour still adds up. If recorded rows already hold more energy than the
statistics, real readings win and a warning in the log names the hour.

With *Send to PVOutput* on, the period is sent like any backlog (statuses PVOutput
already has are sent again to add fields); off, it is only stored for a later reupload.

```yaml
action: pvoutput_uploader.import_from_recorder
data:
  start: "2026-09-01 00:00:00"
  upload: true
```

![History upload in progress](https://raw.githubusercontent.com/darek-margas/ha-pvoutput-uploader/main/docs/images/pvoutput-history-upload.png)

## Clear queued history

The **Clear queued history** button (Controls) takes the waiting backlog off the queue:
statuses older than the last two upload intervals, and queued daily totals. Current
statuses keep going. Nothing is deleted: cleared statuses stay in the log as unsent
(**Cleared samples**), and a reupload *since the first unsent status* sends them again.
Useful when a long backlog is not wanted after all, or to stop a reupload.
