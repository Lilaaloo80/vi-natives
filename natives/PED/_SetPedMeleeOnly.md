---
ns: PED
aliases: ["_SET_PED_MELEE_UNARMED_ONLY"]
confidence: rage.tools iter1-medium
---
## _SET_PED_MELEE_ONLY

```c
// 0x00B9ADCF9CDA1D8F
void _SET_PED_MELEE_ONLY(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD9D90",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BD9D90->0x04BE0610 toggles bit 2 of melee comp +0x10DA9 and dirty bit 0x10 (+0x10DAC), creating melee comp when true; called in couchloader.cs right after TASK_MELEE; sorts between _SET_PED_MELEE_MOVESET and _SET_PED_MELEE_REACTION_FLAG; not stungun ground time."
}
```
