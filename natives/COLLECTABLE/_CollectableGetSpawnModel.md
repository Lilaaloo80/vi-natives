---
ns: COLLECTABLE
aliases: ["_COLLECTABLE_GET_REWARD_ITEM", "_COLLECTABLE_GET_SAVE_ID"]
confidence: rage.tools iter2-medium
---
## _COLLECTABLE_GET_SPAWN_MODEL

```c
// 0xB1C45259EB284998
Hash _COLLECTABLE_GET_SPAWN_MODEL(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CCF340",
 "calls": 23,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Resolves the collectable definition and returns the value its vfunc +0x18 writes; story scripts pass it to REQUEST_MODEL, gamemodes builds spawn descriptors with it plus TintIndex/fixed data. Order _GET_REWARD_FOR_TYPE..COLLECTABLE_GET_SUBCATEGORY"
}
```
