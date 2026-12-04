---
ns: PED
confidence: rage.tools estimate low
---
## _UPDATE_ENTITY_KNOWLEDGE_FOR_PED

```c
// 0xCFAD082CABF447A9
void _UPDATE_ENTITY_KNOWLEDGE_FOR_PED(Ped p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDCB10",
 "calls": 36,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: ped targeting component (144f20050) -> the registration routine REGISTER_TARGET uses, with flags (1,1,1,0), which computes LOS status for the target. Scripts call it with the player ped next to REGISTER_TARGET. Noun guessed."
}
```
