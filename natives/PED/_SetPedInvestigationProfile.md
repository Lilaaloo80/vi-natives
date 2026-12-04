---
ns: PED
aliases: ["_SET_PED_IDLE_PROFILE"]
confidence: rage.tools estimate low
---
## _SET_PED_INVESTIGATION_PROFILE

```c
// 0xA2EC0942BAD52D3C
void _SET_PED_INVESTIGATION_PROFILE(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD92E0",
 "calls": 32,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (ped,hash): stores hash at comp 0x40 sub-profile slot +0x160 (2nd of 4 under the perception profile +0x158) and rebuilds comp 0xB; reset twin 0xB1F8; window SET_PED_GRAVITY..SET_PED_IS_IGNORED_BY_AUTO_OPEN_DOORS; noun a guess"
}
```
