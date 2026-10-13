# PVOutput Uploader for Home Assistant

A Home Assistant integration that sends your solar, consumption, battery and other
sensor readings to [PVOutput](https://pvoutput.org), and can read them back.

What sets it apart from a `rest_command` automation:

- **No gaps.** It keeps its own 5-minute history log (91 days by default). Whatever
  stops the uploads (PVOutput down, the internet out, the hourly limit, uploading
  switched off), the data waits in the log and is sent when uploading can continue.
- **Any period can be sent again**, like the PVOutput service of the IoTaWatt firmware.
- **History before you installed it** can be imported from Home Assistant's recorder.
- **Every PVOutput field**, including extended (v7-v12) and battery (b1-b6) fields for
  donor accounts, mapped from the UI.
- **Download too:** fields can be read back from PVOutput into sensors, and PVOutput's
  history is kept as hourly Home Assistant statistics.

## Pages

| Page | For |
|---|---|
| [Installation and first site](Installation-and-first-site) | Getting it running |
| [Mapping your sensors](Mapping-your-sensors) | Which sensor goes to which field, units, battery fields |
| [Field modes](Field-modes) | Send, Record only, Download, and the selects |
| [No gaps: how recovery works](No-gaps-how-recovery-works) | What happens when uploads stop, and what you need to do (usually nothing) |
| [Reupload and import](Reupload-and-import) | Sending history again, filling the log from Home Assistant |
| [PVOutput history in Home Assistant](PVOutput-history-in-Home-Assistant) | Downloading PVOutput's history into statistics |
| [Rate limits](Rate-limits) | How the hourly request limit is shared |
| [Recipes](Recipes) | IoTaWatt alongside, Victron battery state, automations, dashboard cards |
| [Entities reference](Entities-reference) | Every sensor, switch, select and button |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | Unknown values, rejected samples, debug logging |

The [README](https://github.com/darek-margas/ha-pvoutput-uploader#readme) is the
complete reference; these pages walk through it by task.
