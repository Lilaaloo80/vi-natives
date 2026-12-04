---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _DISABLE_VEHICLE_STATES_IN_RANGE

```c
// 0x3DC6DBB87789B026
void _DISABLE_VEHICLE_STATES_IN_RANGE(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A80A50",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: fire comp: for up to 32 model damage-state entries whose [+0x10,+0x14] range holds the float clears bit i of mask +0x13c, stores float at +0x248, sets +0x250|8; shops pass 300.0; exec after _DISABLE_VEHICLE_SHOT_DAMAGE"
}
```
