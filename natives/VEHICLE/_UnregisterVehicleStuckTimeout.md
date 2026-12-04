---
ns: VEHICLE
aliases: ["_UNSET_VEHICLE_SCRIPT_SLOT", "_UNASSIGN_VEHICLE_SLOT"]
confidence: rage.tools iter2-medium
---
## _UNREGISTER_VEHICLE_STUCK_TIMEOUT

```c
// 0x3662484A019EC053
void _UNREGISTER_VEHICLE_STUCK_TIMEOUT(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A96AE0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Zeroes int +0x230+index*4 of vehicle comp 144db7a10: the single-slot twin of _REGISTER_VEHICLE_STUCK_TIMEOUT (writes that slot) and _UNREGISTER_ALL_VEHICLE_STUCK_TIMEOUTS (zeroes all 4, the rva just before). introairboat passes 1."
}
```
