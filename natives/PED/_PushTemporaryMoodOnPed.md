---
ns: PED
aliases: ["_PUSH_PED_TEMPORARY_MOOD"]
confidence: rage.tools iter2-medium
---
## _PUSH_TEMPORARY_MOOD_ON_PED

```c
// 0x516322E6F37A93FD
void _PUSH_TEMPORARY_MOOD_ON_PED(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD3A80",
 "calls": 60,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "pushes the hash on the same ped mood stack +0x1640 without the persistent-store check of _PUSH_MOOD_ON_PED and applies the record; 0xDB77 removes it; scripts pass partner ped with 0xC078C60E while armed"
}
```
