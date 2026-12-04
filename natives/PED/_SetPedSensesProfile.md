---
ns: PED
confidence: rage.tools iter2-medium
---
## _SET_PED_SENSES_PROFILE

```c
// 0x98BD55FC51470162
void _SET_PED_SENSES_PROFILE(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDA6B0",
 "calls": 45,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(ped,hash): stores hash at comp 0x40 sub-profile slot +0x15C (1st under perception profile +0x158), rebuilds comp 0xB via 14136B860; reset twin 0x4872; set on guards/animals with REGISTER_TARGET; window SET_PED_RELATIONSHIP_GROUP_HASH..SET_PED_SWEAT"
}
```
