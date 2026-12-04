---
ns: PED
aliases: ["_PED_ADD_RELATIONSHIP_GROUP_ENEMY"]
confidence: rage.tools iter1-medium
---
## _PED_ADD_TO_RELATIONSHIP_GROUP

```c
// 0xE90E5163FC1F8EA4
void _PED_ADD_TO_RELATIONSHIP_GROUP(Ped p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BD2CE0",
 "calls": 13,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x04BD2CE0->FUN_144be6600 looks up groupHash in relationship-group map DAT_14a9e9058, calls FUN_141642390 with kind 5/6 per toggle, and propagates across companion comp 0xe (+0x680); airportheistdatahack/robbergetvehicle pass (ped,hash,1). Not PED_COWER_IN_PLACE."
}
```
