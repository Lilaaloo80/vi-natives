---
ns: TASK
aliases: ["_TASK_VEHICLE_IS_PARKING"]
confidence: rage.tools exe-ghidra-medium
---
## _TASK_VEHICLE_IS_AUTOPILOT_ACTIVE

```c
// 0xBCC93DCE29E0A883
BOOL _TASK_VEHICLE_IS_AUTOPILOT_ACTIVE(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C9900",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "1444d8f20: CVehicle intelligence +0x78, looks up task type 0x1e2, the vehicle-only task 0xB79C starts; scripts test it together with 0xB3BF on the partner's vehicle (GET_VEHICLE_PED_IS_USING)"
}
```
