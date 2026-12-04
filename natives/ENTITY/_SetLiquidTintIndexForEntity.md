---
ns: ENTITY
aliases: ["_SET_LOCAL_PHASE_OFFSET_FOR_ENTITY", "_SET_LIVERY_TINT_INDEX_FOR_ENTITY"]
confidence: rage.tools iter1-high
---
## _SET_LIQUID_TINT_INDEX_FOR_ENTITY

```c
// 0x65813967860DE210
void _SET_LIQUID_TINT_INDEX_FOR_ENTITY(Entity p0, int tintIndex);
```

## Parameters
* **p0**:
* **tintIndex**:

## Research
```json
{
 "rva": "0x03C156E0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C156E0->143c24b40 uses ext 0x11 helper 143c24b80 (shared solely with _SET_LIQUID_LEVEL_FOR_ENTITY), computes tint UV via 14374b2c0 (SET_OBJECT_TINT_INDEX), writes ext+0x12c & dirty+0x228; fed by _ITEMDATABASE_GET_ITEM_TINT_INDEX; sorts after LIQUID_LEVEL."
}
```
