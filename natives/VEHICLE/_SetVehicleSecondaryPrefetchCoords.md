---
ns: VEHICLE
aliases: ["_SET_VEHICLE_SECURITY_AREA"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_SECONDARY_PREFETCH_COORDS

```c
// 0xFA91C563F03ADBB8
void _SET_VEHICLE_SECONDARY_PREFETCH_COORDS(Vector3 p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A94550",
 "calls": 48,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (coords,int) builds a 0x7b0 prefetch-frustum record (helper of _ADD_PREFETCH_FRUSTUM) into a script queue; 14275ffe0 flushes it each frame into the prefetch list. Called on chase-vehicle coords. 'SECONDARY' fills window SEARCHLIGHT..SHOOT."
}
```
