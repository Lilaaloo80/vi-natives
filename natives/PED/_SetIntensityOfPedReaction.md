---
ns: PED
aliases: ["_SET_LAW_ACCURACY_MODIFIER"]
confidence: rage.tools iter2-stub
---
## _SET_INTENSITY_OF_PED_REACTION

```c
// 0x72E02A6409A77DFF
void _SET_INTENSITY_OF_PED_REACTION(Ped p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD7310",
 "calls": 28,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Stub: resolves the ped and does nothing. Scripts pass 0.25..1.0 beside SET_PED_ACCURACY and TASK_COMBAT_PED; noun is a guess; sorts SetInputExclusive..SetInteractionAnimNode"
}
```
