---
ns: VEHICLE
aliases: ["_IS_VEHICLE_PICK_UP_ROPE_ACTIVE"]
confidence: rage.tools estimate low
---
## _IS_VEHICLE_PICK_UP_ROPE_READY

```c
// 0x698DDFF64BCF35EE
BOOL _IS_VEHICLE_PICK_UP_ROPE_READY(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8A480",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: needs the pick-up rope gadget (_VEHICLE_IS_TOW_TRUCK test), then ANDs a per-object check (all fragment children flag +0x50 bit0) over every entity on the rope attachments +0x1c4/+0x1c8. Steal-safe script pulls with INPUT_VEH_ACCELERATE when true."
}
```
