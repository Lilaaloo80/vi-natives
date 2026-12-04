---
ns: PED
aliases: ["_SET_PED_FORCED_REACTION_FLAG"]
confidence: rage.tools estimate low
---
## _SET_SCRIPT_FORCED_REACTION_FLAG

```c
// 0x3AC3AA15CAAC2F42
void _SET_SCRIPT_FORCED_REACTION_FLAG(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BDB630",
 "calls": 27,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: one-way OR of bit 0x20 into byte +0xe6d of ped comp 0x25, no clear twin. Called after APPLY_FORCE shoves, KNOCK_PED_OFF_VEHICLE, before flee/combat or death. Window SET_SCENARIO_PED_DENSITY..SET_SCRIPT_THREAD_PRIORITY."
}
```
