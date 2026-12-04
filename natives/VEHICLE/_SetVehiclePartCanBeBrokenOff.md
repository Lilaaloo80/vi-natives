---
ns: VEHICLE
aliases: ["_SET_VEHICLE_CAN_DETACH_PARTS"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_PART_CAN_BE_BROKEN_OFF

```c
// 0x4206462198644846
void _SET_VEHICLE_PART_CAN_BE_BROKEN_OFF(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x02B79260",
 "calls": 39,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: damage component 0x15 (created if absent) +0x2b0 bit1 = !toggle; always called with 0x5F3B (bit0) and 0x763A (bit2) to enable damage; no getter. Sorts after _SET_VEHICLE_PARAMETER_TO_DEFAULT, before 0x763A; bit meaning guessed."
}
```
