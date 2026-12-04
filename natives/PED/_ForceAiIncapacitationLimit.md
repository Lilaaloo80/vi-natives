---
ns: PED
aliases: ["SET_FORCE_FOOTSTEP_UPDATE", "_FORCE_ALERTNESS", "_FORCE_ACTIVATE_PED_TRACKING_MODE"]
confidence: rage.tools estimate low
---
## _FORCE_AI_INCAPACITATION_LIMIT

```c
// 0x8132D53686975CF3
void _FORCE_AI_INCAPACITATION_LIMIT(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BC9E20",
 "calls": 115,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: makes the ped incapacitatable (142b82f30, shared with _FORCE_AI_INCAPACITATION), creates comp 0x15 and writes int +0x20->+0x128 beside _SET_PED_KNOCKOUT_THRESHOLD's +0x120; scripts pass 0/1/2/10 on enemies. Sorts before FORCE_AI"
}
```
