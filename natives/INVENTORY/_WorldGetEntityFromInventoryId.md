---
ns: INVENTORY
aliases: ["_WORLD_GET_ENTITY_FROM_ID"]
confidence: rage.tools estimate low
---
## _WORLD_GET_ENTITY_FROM_INVENTORY_ID

```c
// 0xB5AD4707FB5E74A2
Entity _WORLD_GET_ENTITY_FROM_INVENTORY_ID(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E930E0",
 "calls": 13,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: inventory map 0x14A922BD8 (140B44D50) by id, returns a handle for its +0x130 owner entity (null if none). Scripts test IS_ENTITY_A_PED and pass it to _SET_ENTITY_OWNER. Subblock end after _WEAPON_GET_OBJECT_FROM_INVENTORY_ITEM."
}
```
