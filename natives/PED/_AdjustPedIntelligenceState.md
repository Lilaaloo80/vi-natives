---
ns: PED
aliases: ["_ADJUST_PED_MOTION_SETTING"]
confidence: rage.tools iter1-medium
---
## _ADJUST_PED_INTELLIGENCE_STATE

```c
// 0xD8FF533273B5F9E3
void _ADJUST_PED_INTELLIGENCE_STATE(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044FC2C0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "14451cd50 resolves ped and writes byte param_2 to +0x450 of ped intelligence sub-object +0x1720 (0x1405295a0, shared with TASK_SKY_DIVE/PARACHUTE/CLIMB_LADDER); motelgetpainkillers.cs:20046 passes (PLAYER_PED_ID(),10). Not SET_PED_MOTION_BLUR; Add..Alter."
}
```
