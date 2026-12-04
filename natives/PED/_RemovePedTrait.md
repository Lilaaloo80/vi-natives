---
ns: PED
confidence: rage.tools estimate low
---
## _REMOVE_PED_TRAIT

```c
// 0x2FCC5740A93ADE31
void _REMOVE_PED_TRAIT(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD4630",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (ped,hash): removes hash from comp 0x40 list +0x148 (swap-remove), clears it from the 4 sub-profile slots (+0x148/+0x160/+0x178/+0x190) of comp 0xB and recomputes the multiplier; exact twin of 0x3CA1, same 0xA5F07D2E in script; noun a guess"
}
```
