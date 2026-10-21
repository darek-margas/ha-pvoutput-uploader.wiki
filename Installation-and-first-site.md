# Installation and first site

## Install

PVOutput Uploader is in HACS's default list, so no custom repository is needed:

1. In HACS, search for **PVOutput Uploader** and download it. Or open it in HACS
   directly:
   [Open in HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=darek-margas&repository=ha-pvoutput-uploader&category=integration)
2. Restart Home Assistant.

Betas are published as GitHub pre-releases; HACS offers them only with *Show beta
versions* turned on for the integration.

**Added it as a custom repository earlier?** Nothing to do: it keeps updating the same
way.

## Add a PV site

**Settings → Devices & services → Add integration → PVOutput Uploader.**

You need two things from pvoutput.org, under *Settings → API Settings*:

- **API key**, with API access enabled (it needs write access).
- **System ID**, the number of the system the statuses belong to.

The status interval (5, 10 or 15 minutes) and whether the account is a donor are read
from PVOutput. Each PVOutput system is one site; use **Add PV Site** to add another.

![Two PV sites and the Add PV Site button](https://raw.githubusercontent.com/darek-margas/ha-pvoutput-uploader/main/docs/images/pvoutput-sites.png)

## Add your first fields

Open **Configure → Add field**. Each field is filled from one of:

- **A sensor**: recorded every 5 minutes into the history log, e.g. solar energy for
  `v1`, grid voltage for `v6`.
- **A fixed value**: the same number in every status, e.g. battery size for `b3`.
- **From PVOutput**: nothing is sent; the field is read back into a sensor.

A typical first site:

| Field | Sensor | Value per interval |
|---|---|---|
| v1 Energy Generation | solar energy counter (kWh, lifetime or daily) | Energy since midnight |
| v2 Power Generation | solar power (W or kW) | Average |
| v5 Temperature | outside temperature | Average |
| v6 Voltage | grid voltage | Average |

See [Mapping your sensors](Mapping-your-sensors) for all fields and their units.

## Then, optionally

- **Configure → Import history from Home Assistant** fills the log for the days before
  you installed, and sends them. See [Reupload and import](Reupload-and-import).
- **Configure → Download history from PVOutput** brings PVOutput's past into Home
  Assistant statistics. See [PVOutput history in Home Assistant](PVOutput-history-in-Home-Assistant).

## Moving from a `rest_command` automation

If you already send to PVOutput with an automation, turn it off once the fields are
added, so statuses are not sent twice. Then import the time since your automation's
last good upload, if anything is missing.
