---
ns: PED
aliases: ["_GET_POINT_ON_NAVMESH_NEAR_PED", "_GET_POINT_FROM_PED_TASK"]
confidence: rage.tools iter1-medium
---
## _GET_POINT_FOR_PED_ITEM_INTERACTION

```c
// 0xEC17EE9CC45CD0F3
BOOL _GET_POINT_FOR_PED_ITEM_INTERACTION(Ped p0, Vector3* p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BCE2A0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "0x04BCE2A0->FUN_144be9210 finds task 0x162 (item interaction, FUN_144f3e9a0), queries +0x650 slot 0x510+b*0x80 from ped pos (+0x70), writes Vector3 out on success (worldevents.shops, shared). Wrong args/body for GET_POS_FROM_FIRED_EVENT."
}
```
