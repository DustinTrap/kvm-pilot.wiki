# Hardware Compatibility (community-reported)

> ⚠️ **PREVIEW — not yet real community data.** This page is seeded with **12 synthetic** demo run(s) and **1 real** run(s) to exercise the reporting pipeline. Cells marked with synthetic data are illustrative only; do **not** rely on them. Synthetic rows are purged once genuine submissions arrive.

_Auto-generated from 13 test run(s) · last updated 2026-07-03 16:26 UTC_

Each cell shows the **pass rate** and sample count **n** for a capability on a device+firmware combo. Cells with fewer than 3 runs show `…` (insufficient data); `·` = never exercised.

> **†  destructive capability.** `power`, `virtual_media` and `firmware_update` verdicts are safety-relevant — a green cell means *reported working*, not a guarantee. Read the device caveats before relying on a remote flash.

| Device | Firmware | info | snapshot | healthcheck | logs | power_state | virtual_media† | power† | firmware_update† |
|---|---|---|---|---|---|---|---|---|---|
| **dell iDRAC9** | 6.10.30.00 | ✅&nbsp;100%<br><sub>n=3</sub> | · | ✅&nbsp;100%<br><sub>n=3</sub> | · | ✅&nbsp;100%<br><sub>n=3</sub> | ✅&nbsp;100%†<br><sub>n=3</sub> | ✅&nbsp;100%†<br><sub>n=3</sub> | · |
| **gl.inet RM1PE** | V1.5.1 release2 | ✅&nbsp;100%<br><sub>n=4</sub> | ✅&nbsp;100%<br><sub>n=4</sub> | ✅&nbsp;100%<br><sub>n=4</sub> | ✅&nbsp;100%<br><sub>n=4</sub> | ✅&nbsp;100%<br><sub>n=4</sub> | · | · | ❌&nbsp;0%†<br><sub>n=3</sub> |
| **gl.inet RM1PE** | V1.9.1 release1 | …&nbsp;n=2 | …&nbsp;n=2 | …&nbsp;n=1 | · | · | · | · | …&nbsp;n=2 |
| **pikvm PiKVM v4** | 4.82 | ✅&nbsp;100%<br><sub>n=4</sub> | ✅&nbsp;100%<br><sub>n=4</sub> | ✅&nbsp;100%<br><sub>n=4</sub> | ✅&nbsp;100%<br><sub>n=4</sub> | ✅&nbsp;100%<br><sub>n=4</sub> | ⚠️&nbsp;75%†<br><sub>n=4</sub> | ✅&nbsp;100%†<br><sub>n=4</sub> | · |

Legend: ✅ all-pass · ⚠️ mixed · ❌ all-fail · … insufficient (n<3) · · not tested
