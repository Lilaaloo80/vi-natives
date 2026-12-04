---
ns: PED
aliases: ["_ADD_PED_TARGET_ACTION_DISABLE_FLAG"]
confidence: rage.tools estimate low
---
## _ADD_PED_TRAIT

```c
// 0x3CA1D725E547A8A6
void _ADD_PED_TRAIT(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BC65B0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (ped,hash): appends hash to unique list comp 0x40 +0x148 (count +0x150), then puts it in a free one of 4 sub-profile slots of perception comp 0xB and multiplies their table (0x148FDFB88) floats into +0x270; twin of 0x2FCC; noun a guess"
}
```
