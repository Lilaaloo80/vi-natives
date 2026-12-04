---
ns: TASK
aliases: ["_TASK_DISEMBARK_VEHICLE"]
confidence: rage.tools iter1-medium
---
## _TASK_CLIMB_OUT_OF_VEHICLE

```c
// 0x4A5BE6D558397AB4
void _TASK_CLIMB_OUT_OF_VEHICLE(Ped p0, Vehicle p1, int timeout, int flag, float speed, int flags);
```

## Parameters
* **p0**:
* **p1**:
* **timeout**:
* **flag**:
* **speed**:
* **flags**:

## Research
```json
{
 "rva": "0x04BF9D30",
 "calls": 15,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "0x04BF9D30 (impl 0x04bfd0f0) mirrors _TASK_BOARD_VEHICLE (flag 0x1000000) and submits ScriptTaskTypes::SCRIPT_TASK_DISEMBARK_VEHICLE (0x1e); wrapper+impl sort before TASK_COMBAT_PED_AT_COORDS (0x04bfcf50), so _TASK_DISEMBARK_VEHICLE fails window; narcoboatrunner.cs:2201. [RDR2 same native: _TASK_DISEMBARK_VEHICLE] [RDR"
}
```
