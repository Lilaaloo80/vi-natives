---
ns: PED
aliases: ["_FIND_CLOSEST_ENTITY_FOR_PED"]
confidence: rage.tools iter2-medium
---
## _FIND_BEST_TARGET_FOR_PED

```c
// 0x13B739484ECAD9A9
Entity _FIND_BEST_TARGET_FOR_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF3930",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "Player branch reads targeting list (ped comp +0x10a0, 0xc0 entries); else gathers in-range entities (14096ac80) and takes first of 5 rated 1 by the target evaluator (14096adb0 returns 4/0xc0 out-of-range codes). Bool keeps type-2 (vehicle) only."
}
```
