---
ns: TASK
aliases: ["_TASK_VEHICLE_RIDE_IN"]
confidence: rage.tools iter1-medium
---
## _TASK_VEHICLE_REMAIN_NEAR

```c
// 0x5BECFEAEC355D2C9
void _TASK_VEHICLE_REMAIN_NEAR(Ped p0, Vehicle p1, BOOL p2, float p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044C9E20",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "0x044C9E20->FUN_1444d7f20 resolves vehicle(+0x30==2), constructs task via FUN_1434f87c0 (interaction targets FUN_145071840), sets +0x1d4 bit3 and +0x1fc=duration, dispatches ScriptTaskTypes[0xd5](_0xA4FA1D4A); compoundcriminalcartheftring.cs calls (ped,veh,1,-1.0) after exit."
}
```
