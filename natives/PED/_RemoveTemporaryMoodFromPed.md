---
ns: PED
aliases: ["_REMOVE_TEMPORARY_PED_MOOD"]
confidence: rage.tools iter2-medium
---
## _REMOVE_TEMPORARY_MOOD_FROM_PED

```c
// 0xDB77266A4B13AB46
void _REMOVE_TEMPORARY_MOOD_FROM_PED(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD4750",
 "calls": 71,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "removes the hash from the ped mood stack +0x1638 only (143600240) and reverts its record (143600060); _REMOVE_MOOD_FROM_PED also clears the persistent store; same hashes as 0x5163 on the partner ped"
}
```
