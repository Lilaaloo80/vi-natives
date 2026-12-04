---
ns: MISC
aliases: ["GET_CLOSEST_ITEM_INDEX", "_GET_ALL_MAP_STATES_IN_GROUP"]
confidence: rage.tools iter2-medium
---
## _GET_ALL_RESPAWN_ANIM_SCENES_FOR_TYPE

```c
// 0x57231A401EEB48B5
int _GET_ALL_RESPAWN_ANIM_SCENES_FOR_TYPE(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C19150",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Key -> swiss-table record of 0x70-byte entries; writes each entry hash (0 when its +0x60 condition fails for the player) into the array, returns count. shared.cs keys rsp_sit_bench and tests scripted@respawns@... scenes with _CAN_CREATE_ANIM_SCENE"
}
```
