---
ns: ANIMSCRIPT
aliases: ["_GET_VEHICLE_WHEEL_ROTATION_SPEED", "_GET_VEHICLE_WHEEL_OFFSET"]
confidence: rage.tools estimate low
---
## _ANIMSCRIPT_GET_SUSPENSION_COMPRESSION

```c
// 0xFE9AEBD6F9FD3B0E
BOOL _ANIMSCRIPT_GET_SUSPENSION_COMPRESSION(Any* p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x031827F0",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: vehicle (class 0x40000) wheel by bone via radius helper, writes float +0x14 of wheel contact state +0x1188. Order needs BREATH_PHASE < x < 0xB898 (a ped getter) < GET_VEHICLE_WHEEL_RADIUS, so no GetVehicleWheel* name fits; quantity guessed."
}
```
