---
ns: LAW
aliases: ["_GET_ARE_CHARGES_PENDING_FOR_PED"]
confidence: rage.tools iter1-medium
---
## _GET_ARE_LAW_IGNORING_PED_APPEARANCE

```c
// 0x43D99B6876AB6B17
BOOL _GET_ARE_LAW_IGNORING_PED_APPEARANCE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E84C70",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03E84C70->0x143eb3150 resolves Ped, reads bit 4 of law component +0x10 (same bit set by 0x03E90100 _SET_AMBIENT_LAW_IGNORE_PED); gamemodes.cs:255947 skips mask/recognition checks when true; sorts between _GET_ARCHETYPE_HASH_KEY and _GET_BALL_*; not GET_BOUNTY"
}
```
