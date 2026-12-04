---
ns: PLAYER
aliases: ["_PED_SET_DEAD_EYE_AURA_PRESET"]
confidence: rage.tools estimate low
---
## _OVERRIDE_SPECIAL_FOCUS_TYPE_FOR_PED

```c
// 0xD552A25ECFC8B5DD
void _OVERRIDE_SPECIAL_FOCUS_TYPE_FOR_PED(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04504310",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes the hash to +0x110 of the ped's special ability of class 0x62C2979F (slot +0x70/+0x78); coastguardstealhelis passes 0x25A7CF01 or 0 right after _OVERRIDE_SPECIAL_FOCUS_PRESET_FOR_PED on slots 0/1; sorts after it."
}
```
