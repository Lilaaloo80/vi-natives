---
ns: ITEMDATABASE
aliases: ["_GET_INSTANCE_HAS_COMPONENT_OF_KIND", "_GET_INSTANCE_ITEM_HAS_COMPONENT_OF_KIND"]
confidence: rage.tools estimate low
---
## _GET_INSTANCE_ITEM_HAS_SPAWN_POINT

```c
// 0xAABEA727DE03C1ED
BOOL _GET_INSTANCE_ITEM_HAS_SPAWN_POINT(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83540",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: instance pool 14a922ec8 guid -> content map 14a922c08 entry, 141fc5960(entry, kind 2) finds a component; kind 2 is what scripts pass _TRY_GET_SPAWN_POINT_FOR_GUID. Between _GET_INSTANCE_ITEM_DATABASE_KEY and ..._HASH."
}
```
