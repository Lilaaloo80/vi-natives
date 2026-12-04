---
ns: VEHICLE
aliases: ["_GET_MOD_ITEM_COMPATIBILITY", "_GET_MOD_ITEM_DEFINITION"]
confidence: rage.tools estimate low
---
## _GET_MOD_ITEM_LINKED_ITEMS

```c
// 0x59D18972BBE09530
BOOL _GET_MOD_ITEM_LINKED_ITEMS(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A843D0",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: key looked up in mod item table DAT_14ab83eb8; collects the item's entries as (kind,key) pairs into the out ref, false when absent. shared.cs switches on kind 1..4, passes kind 4 keys to _GET_MODIFIER_ITEM_KEYS. Sorts before _GET_MOD_ITEMS_FOR_SLOT."
}
```
