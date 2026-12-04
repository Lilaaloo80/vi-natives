---
ns: PED
confidence: rage.tools estimate low
---
## _RESET_PED_INVESTIGATION_PROFILE

```c
// 0xB1F8CF64CD9B6CBB
void _RESET_PED_INVESTIGATION_PROFILE(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD4EA0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: (ped): zeroes comp 0x40 profile slot +0x160 (the slot 0xA2EC sets) and rebuilds comp 0xB via 14136B860; twin noun shared with 0xA2EC; sits between _RESET_PED_INJURY_STATE and _RESET_PED_LIMB_HEALTH, which rules out IDLE"
}
```
