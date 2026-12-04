---
ns: PED
aliases: ["_SET_PED_TEMPORARY_COMBAT_MODIFIER"]
confidence: rage.tools iter2-medium
---
## _SET_PED_TEMPORARY_ACCURACY

```c
// 0x7C3F6121E0BB481D
void _SET_PED_TEMPORARY_ACCURACY(Ped p0, float p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03CD8710",
 "calls": 29,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "If value>0 stores it at combat component +0x1618 with expiry timer+ms at +0x161c. Values 60-90 for partner peds, 1.0 for enemies beside accuracy-vs-player 0.05: a 0-100 accuracy. Sibling of _SET_PED_TEMPORARY_SHOOT_RATE, sorts before it."
}
```
