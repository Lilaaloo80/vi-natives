---
ns: WEAPON
aliases: ["_IS_MOTION_STATE_ACTIVE", "_HAS_PED_WEAPON_ASSETS_LOADED"]
confidence: rage.tools iter1-medium
---
## _HAS_WEAPON_ASSETS_LOADED_FOR_PED

```c
// 0xB9F2DF547214DCD0
BOOL _HAS_WEAPON_ASSETS_LOADED_FOR_PED(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044C0360",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x044C0360->0x044f4230: resolves Ped, searches carried-weapon comp +0x50/+0x58 by hash, checks streaming via FUN_1412eb0d0 and object drawable ready; scripts gate until true; NOT HAS_WEAPON_GOT_WEAPON_COMPONENT (Object); fits HAS_STREAMED_TXD_LOADED..IS_MOVE_BLEND_RATIO_RUNNING."
}
```
