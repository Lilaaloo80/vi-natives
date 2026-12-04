---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_VEHICLE_TEMP_ACTION_FOR_VEHICLE

```c
// 0x54FFAD20089058F9
void _TASK_VEHICLE_TEMP_ACTION_FOR_VEHICLE(Vehicle p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044CA3C0",
 "calls": 83,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x044CA3C0->FUN_1444d6430->SharedBy3_TaskVehicleTempAction(null_ped,veh,action,time,0,0), ScriptTaskTypes[0xdb]=SCRIPT_TASK_VEHICLE_TEMP_ACTION; vehicle-only overload (NOT TASK_VEHICLE_PLAY_ANIM); scripts pass _TAG_GET_VEHICLE and actions 9/34; fits window."
}
```
