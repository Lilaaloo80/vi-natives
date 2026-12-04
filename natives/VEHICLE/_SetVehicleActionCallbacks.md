---
ns: VEHICLE
aliases: ["_UPDATE_VEHICLE_EVENT_CALLBACKS"]
confidence: rage.tools iter2-medium
---
## _SET_VEHICLE_ACTION_CALLBACKS

```c
// 0x1D9249664F42B3DC
void _SET_VEHICLE_ACTION_CALLBACKS(Vehicle p0, Any p1, Any p2, Any p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x03826B40",
 "calls": 3,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Same manager as _GET_VEHICLE_ACTIONS; stores three script delegates at +0x3544/+0x3554/+0x3564 (0 clears). shared.cs registers on EVENT_PED_ENTERED_TRANSPORT (first gets the entry array) and passes (0,0,0) on exit."
}
```
