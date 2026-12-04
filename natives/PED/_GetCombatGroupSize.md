---
ns: PED
confidence: rage.tools iter2-medium
---
## _GET_COMBAT_GROUP_SIZE

```c
// 0x2DCDECD1DE3C225A
int _GET_COMBAT_GROUP_SIZE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD1070",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Looks the group hash up in combat-group map 0x149e40c58 and returns int +0xe8, beside the member list +0xd8 that _EMPTY_COMBAT_GROUP walks; scripts test <1 / >=1. After _GET_COMBAT_GROUP_DEFINITION in window GET_COMBAT_FLOAT..GET_CURRENT_TARGET_FOR_PED"
}
```
