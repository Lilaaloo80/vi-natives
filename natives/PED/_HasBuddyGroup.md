---
ns: PED
aliases: ["_HAS_ANY_GROUP_MEMBERS", "_HAS_COMPANION_GROUP"]
confidence: rage.tools iter2-medium
---
## _HAS_BUDDY_GROUP

```c
// 0xB35BDC5ED8786CF9
BOOL _HAS_BUDDY_GROUP(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCEC50",
 "calls": 178,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "buddy component of the ped (same struct as _SET_ENABLE_BUDDY_MODE +0x688, tag joaat buddy): true when its +0x680 group handle resolves; scripts call it before 0xABF6 and re-grouping buddies; before _HAS_ENTITY_BEEN_DAMAGED..."
}
```
