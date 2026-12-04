---
ns: VEHICLE
aliases: ["_ADD_ATTACHMENT_EXCLUSION_FOR_VEHICLE", "_ADD_PICKUP_TARGET_FOR_TOW_TRUCK"]
confidence: rage.tools estimate low
---
## _ADD_PICK_UP_ROPE_TARGET_FOR_TOW_TRUCK

```c
// 0xB32331A3C746CB20
void _ADD_PICK_UP_ROPE_TARGET_FOR_TOW_TRUCK(Vehicle p0, Vehicle p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A7E490",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: 4/0. First vehicle must have the pick-up rope gadget (comp +0xd8, +0x121 bit2, as _VEHICLE_IS_TOW_TRUCK); appends 2nd vehicle's pool handle to growable list +0x290/+0x28c. Steal-safe script adds nearby cars to the tow truck. List use unproven."
}
```
