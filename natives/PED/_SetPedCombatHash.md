---
ns: PED
aliases: ["_SET_PED_COMBAT_ATTRIBUTE_HASH", "_SET_PED_COMBAT_GROUP"]
confidence: rage.tools iter1-medium
---
## _SET_PED_COMBAT_HASH

```c
// 0xBE1B8DA3428AAFFE
void _SET_PED_COMBAT_HASH(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD7BC0",
 "calls": 110,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03CD7BC0->0x145dad260 looks up combat preset by hash in 0x147894ef8 (not combat-group map 0x149e40c58) and copies firing pattern +0x17f0, combat info +0x17fc, profiles +0x1804..+0x1810, floats +0x1628; scripts pass Hash(law/default/player). Fits _GOAL.._INFO. [RDR2 same native: _SET_PED_COMBAT_ATTRIBUTE_HASH] [RDR2 s"
}
```
