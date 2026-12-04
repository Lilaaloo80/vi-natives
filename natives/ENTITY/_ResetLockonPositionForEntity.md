---
ns: ENTITY
aliases: ["_RESET_LOD_DIST_FOR_ENTITY", "_RESET_LOCK_ON_DATA_FOR_ENTITY"]
confidence: rage.tools iter2-high
---
## _RESET_LOCKON_POSITION_FOR_ENTITY

```c
// 0x75EDE2B7C4BC2672
void _RESET_LOCKON_POSITION_FOR_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C11E20",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Vehicle/ped/object only: zeroes the 16-byte vector at +0x70 of targeting component 0x3b, the field _SET_LOCKON_POSITION_FOR_ENTITY writes. Same script resets it on the perschar ped once the player leaves two areas. Window ResetGameplayCam..<x<ResetParticle.."
}
```
