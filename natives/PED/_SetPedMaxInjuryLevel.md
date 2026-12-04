---
ns: PED
confidence: rage.tools iter2-medium
---
## _SET_PED_MAX_INJURY_LEVEL

```c
// 0xFACA287A3CDA126B
void _SET_PED_MAX_INJURY_LEVEL(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD98B0",
 "calls": 36,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(ped, 0..6): writes injury comp 0x15 config +0xb0 when not above +0xb4 (_SET_PED_MIN_INJURY_LEVEL), re-enables part entries whose rank reaches it; scripts set 4 before TASK_KNOCKED_OUT, 2 before _FORCE_AI_INCAPACITATION. Window SET_PED_MAX_HEALTH.."
}
```
