---
ns: PED
confidence: rage.tools iter2-medium
---
## _RESET_PED_SENSES_PROFILE

```c
// 0x48726646BBCF10AC
void _RESET_PED_SENSES_PROFILE(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD5140",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(ped): zeroes comp 0x40 sub-profile slot +0x15C that 0x98BD sets and rebuilds comp 0xB (14136B860); called right after 0xF83F; sorts after _RESET_PED_PERCEPTION_PROFILE, before _RESET_PED_STAMINA"
}
```
