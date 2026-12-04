---
ns: VEHICLE
aliases: ["_SET_WITNESS_REPORTS_ENABLED_FOR_VEHICLE"]
confidence: rage.tools estimate low
---
## _SHIELD_VEHICLE_PROOFS

```c
// 0x05ACF97CB2FF90DC
void _SHIELD_VEHICLE_PROOFS(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A954A0",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: health comp (getter of SET_ENTITY_INVINCIBLE) dword +0x10 bit 13 = !toggle, or queues comp 0x17 when false. Burning-car script passes 0 at setup and 1 at cleanup before START_ENTITY_FIRE. Bit meaning unread; must sort Setup.. < x < Should.."
}
```
