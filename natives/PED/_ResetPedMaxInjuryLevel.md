---
ns: PED
aliases: ["_RESET_PED_INJURY_LEVEL"]
confidence: rage.tools iter2-medium
---
## _RESET_PED_MAX_INJURY_LEVEL

```c
// 0xB81803F7C1D71069
void _RESET_PED_MAX_INJURY_LEVEL(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD4F80",
 "calls": 15,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Ped injury comp 0x15 config: sets +0xb0 to 0, the field _SET_PED_MAX_INJURY_LEVEL writes, and refreshes the per-part entries the same way; scripts call it beside _RESET_PED_MENTAL_STATE. Sorts _RESET_PED_LIMB_HEALTH < x < _RESET_PED_MELEE_RANGE."
}
```
