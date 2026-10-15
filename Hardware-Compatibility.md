# Hardware Compatibility (community-reported)

_Auto-generated from 14 test run(s) · last updated 2026-10-15 19:09 UTC_

Each cell shows the **pass rate** and sample count **n** for a capability on a device+firmware combo. Cells with fewer than 3 runs show `…` (insufficient data); `·` = never exercised.

> **†  destructive capability.** `power`, `virtual_media` and `firmware_update` verdicts are safety-relevant — a green cell means *reported working*, not a guarantee. Read the device caveats before relying on a remote flash.

| Device | Firmware | Maturity | info | snapshot | healthcheck | logs | sensors | power_state | virtual_media† | power† | boot_config† | serial_console† | firmware_update† |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **dell Latitude 5411** | 14.1.67 | beta | …&nbsp;n=1 | …&nbsp;n=1 | …&nbsp;n=1 | · | · | …&nbsp;n=1 | · | …&nbsp;n=1 | …&nbsp;n=1 | …&nbsp;n=1 | · |
| **dell Latitude 5411** | 14.1.79 | alpha | …&nbsp;n=2 | …&nbsp;n=2 | …&nbsp;n=2 | · | · | …&nbsp;n=2 | · | …&nbsp;n=1 | · | · | · |
| **dell PowerEdge R710** | iDRAC6 1.95 | beta | …&nbsp;n=1 | · | …&nbsp;n=1 | …&nbsp;n=1 | …&nbsp;n=1 | …&nbsp;n=1 | · | …&nbsp;n=1 | …&nbsp;n=1 | …&nbsp;n=1 | · |
| **gl.inet RM1PE** | V1.5.1 release2 | alpha | ✅&nbsp;100%<br><sub>n=3</sub> | ⚠️&nbsp;33%<br><sub>n=3</sub> | ✅&nbsp;100%<br><sub>n=3</sub> | ✅&nbsp;100%<br><sub>n=3</sub> | · | ✅&nbsp;100%<br><sub>n=3</sub> | …&nbsp;n=1 | · | · | · | …&nbsp;n=2 |
| **gl.inet RM1PE** | V1.9.1 release1 | beta | ✅&nbsp;100%<br><sub>n=7</sub> | ⚠️&nbsp;71%<br><sub>n=7</sub> | ✅&nbsp;100%<br><sub>n=7</sub> | ✅&nbsp;100%<br><sub>n=7</sub> | · | ✅&nbsp;100%<br><sub>n=7</sub> | …&nbsp;n=1 | · | · | · | · |

Legend: ✅ all-pass · ⚠️ mixed · ❌ all-fail · … insufficient (n<3) · · not tested

Maturity (alpha→beta→rc→ga) is **derived from live runs only** by the promotion ladder (#98/#103) and committed in the firmware registry; `—` = no live-derived rating (e.g. synthetic-only rows).
