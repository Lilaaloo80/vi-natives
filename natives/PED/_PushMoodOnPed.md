---
ns: PED
aliases: ["_PUSH_PED_MOOD"]
confidence: rage.tools iter2-medium
---
## _PUSH_MOOD_ON_PED

```c
// 0x5002B783FE5F3AED
void _PUSH_MOOD_ON_PED(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD3A00",
 "calls": 470,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "unless already in the persistent mood store, pushes the hash on ped comp 0x25 stack +0x1640 (count +0x163c, cap +0x1638) and applies its record; _REMOVE_MOOD_FROM_PED undoes both; 470 calls with relaxed/agitated/excited/drunk"
}
```
