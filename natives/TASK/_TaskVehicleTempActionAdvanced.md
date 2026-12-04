---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_VEHICLE_TEMP_ACTION_ADVANCED

```c
// 0x393BD1B3CEC6C703
void _TASK_VEHICLE_TEMP_ACTION_ADVANCED(Ped p0, Vehicle p1, int p2, int p3, BOOL p4, BOOL p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x044CA330",
 "calls": 14,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "0x044CA330->FUN_1444d6470->SharedBy3_TaskVehicleTempAction with ScriptTaskTypes[0xdb]=SCRIPT_TASK_VEHICLE_TEMP_ACTION; exposes task+0x128 flag bits 0/1 that TASK_VEHICLE_TEMP_ACTION hardcodes 0; airportheistarmouredtruck.cs passes (ped,veh,6,3000,1,1); fits window."
}
```
