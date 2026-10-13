# PVOutput history in Home Assistant

PVOutput keeps every status it was sent for a long time (more than a year on a donor
account in our tests). The integration keeps that history in Home Assistant as
**hourly statistics**, one per column PVOutput has, whatever your fields are set to:
v1-v12 and normalised output.

They are named like *My System v2 Power Generation (PVOutput history)*, statistic ID
`pvoutput_uploader:<system id>_v2`.

## Why hourly

Home Assistant takes past data only as hourly long-term statistics; history graphs of
states cannot be filled backwards. The 5 or 10-minute detail is not wasted:

- **Energy** (v1, v3, and v7-v12 set up as energy since midnight) becomes each hour's
  exact total, from PVOutput's running total.
- **Everything else** becomes the hour's mean, min and max over all its statuses, so
  short peaks still show as the hour's max.

From the moment a field is in Download mode, its *from PVOutput* sensor records every
reading, so new data keeps full detail.

## Where it shows

- **Statistics graph card**: pick the statistic by name.
- **Energy dashboard**: energy statistics can be picked even though they have no entity.
- **Developer tools → Statistics**: to check or delete.

There is no entity and no current state. For a live value, set the field to
[Download](Field-modes).

## Daily, by itself

The **Daily history download** switch (Controls, on by default) fetches yesterday every
day after 02:00. Statuses can reach PVOutput late (another uploader catching up, a
reupload), so the two days before yesterday are fetched again too: three requests a
day. After a stop, up to 30 missed days are caught up. Each day fetched is noted at
once, so when the hourly limit interrupts, the next pass asks only for what is missing.

Turning the switch off stops new days; what is there stays.

## Going further back

**Configure → Download history from PVOutput**, with From and To (up to yesterday):

1. It first checks how far back PVOutput has statuses (a few requests). If the start
   has none, it tells you the first day that has, and how many days are missing.
2. The days are fetched in the background, one request per day, using what the hourly
   limit leaves after live statuses.
3. **History download days left** shows the progress; its attributes show the result
   (days with and without detail) and the archive's first day.

A new download replaces one still running.

## Which data wins

- A day PVOutput has statuses for **replaces** what was downloaded for it before
  (PVOutput data may have been corrected).
- A day it has **none** for keeps what was there.

## Hours without statuses

Where PVOutput has no statuses for some hours (a gap, or nothing from midnight to the
first status), the energy counted over them is only known in total. It is shared evenly
by those hours and the next hour with a status, like Import history does. The day's
total stays exact; the spread over such hours is an estimate. Hours with statuses are
exact.

## Download fields get their past

When a field is set to Download, its *from PVOutput* sensor's own statistics are filled
from this history, for the hours **before** the sensor's statistics begin. Hours Home
Assistant recorded itself are never rewritten, and energy totals are lined up so the
Energy dashboard shows no jump where the two meet. Past and live form one series.

## Time zone and daylight saving

Status times are read in Home Assistant's time zone, which should match the system's
time zone in PVOutput. On daylight saving days the day has 23 or 25 hours. In the hour
that repeats when clocks go back, PVOutput holds one status per local time, so that
hour's energy is shared with the hour around it; the day's total stays exact.

## Removing a site

Removing the site deletes its PVOutput history statistics and the hourly copy in the
history log. Nothing at PVOutput is touched: add the site again and download the
history again.

## Requests

| What | Requests |
|---|---|
| Daily download | 3 a day |
| Download history | 1 per day of history, plus a few to check the range |
| Live Download fields | 1 per upload interval (all fields in one request) |

All of them come after live uploads; see [Rate limits](Rate-limits).
