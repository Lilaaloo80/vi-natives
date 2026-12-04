---
ns: PED
aliases: ["_REMOVE_HASHED_REQUEST"]
confidence: rage.tools iter1-medium
---
## _REMOVE_COMBAT_GROUP

```c
// 0xACB7F5570B7A3CA0
void _REMOVE_COMBAT_GROUP(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD5D50",
 "calls": 15,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03CD5D50->0x141948280 locks 0x149e40d98 (shared only with PED::_CREATE_COMBAT_GROUP), finds hash in map 0x149e40c58 (0x140a0f4b0), stops via 0x142e855e0; scripts pass combat enum after _IS_COMBAT_GOAL_VALID; fits RELEASE_PED_VISIBILITY_TRACKING..REMOVE_PED_DEFENSIVE_AREA."
}
```
