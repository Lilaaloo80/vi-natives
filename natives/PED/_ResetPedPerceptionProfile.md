---
ns: PED
confidence: rage.tools iter2-medium
---
## _RESET_PED_PERCEPTION_PROFILE

```c
// 0xF83F8C7E731618B1
void _RESET_PED_PERCEPTION_PROFILE(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD50D0",
 "calls": 22,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(ped): zeroes comp 0x40 master profile slot +0x158 that _SET_PED_PERCEPTION_PROFILE (0x6B61) sets, falls back to the entity default (+600) and rebuilds comp 0xB sub-profiles; called before 0x4872 on animals; window RESERVE_AMBIENT_PEDS..RESURRECT_PED"
}
```
