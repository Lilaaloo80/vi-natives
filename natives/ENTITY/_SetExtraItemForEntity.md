---
ns: ENTITY
aliases: ["_SET_EXTRA_ITEM_FOR_PED"]
confidence: rage.tools iter1-medium
---
## _SET_EXTRA_ITEM_FOR_ENTITY

```c
// 0x11F70E936A5BD8C4
void _SET_EXTRA_ITEM_FOR_ENTITY(Entity p0, Any* p1, int p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x03C151B0",
 "calls": 48,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x03C151B0->143c25270 resolves dynamic entity (peds/vehicles/props), creates comp 0x21 if absent, copies itemData+flags into UNK_1465a3d00 and calls 141bdfe70(ent,&d,slot,flags,0); twin of 0x6DDF beside _SET_LOOT_CASH_AMOUNT; not SET_FORCE_STEP_TYPE."
}
```
