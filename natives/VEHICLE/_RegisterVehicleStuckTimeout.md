---
ns: VEHICLE
aliases: ["_SET_VEHICLE_STAGE_DURATION"]
confidence: rage.tools iter2-medium
---
## _REGISTER_VEHICLE_STUCK_TIMEOUT

```c
// 0x1AD3930C68CFA872
void _REGISTER_VEHICLE_STUCK_TIMEOUT(Vehicle p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A8CB50",
 "calls": 170,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Comp 144db7a10 int +0x230+idx*4 = value; idx 0..3 as IS_VEHICLE_STUCK_TIMER_UP types; 500/5000/10000 ms beside ADD_VEHICLE_UPSIDEDOWN_CHECK; _UNREGISTER_ALL_VEHICLE_STUCK_TIMEOUTS zeroes all four. Window RefreshScriptInstanceTimer..ReleaseItemAsset."
}
```
