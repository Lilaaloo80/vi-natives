---
ns: INVENTORY
aliases: ["_GET_ITEM_ROLE_MAX_LEVEL_COUNT"]
confidence: rage.tools iter1-high
---
## _INVENTORY_GET_ITEM_QUANTITY_IN_PATHSET

```c
// 0xF130826A5222E183
int _INVENTORY_GET_ITEM_QUANTITY_IN_PATHSET(int p0, Hash p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8A700",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x03E8A700->0x143ea7a00 sums itemId quantity in inventoryId within pathset (or item's Hash('default') pathset); shared.cs:512202 passes _ITEMDATABASE_GET_ITEM_PATHSET; sorts before _INVENTORY_GET_ITEM_QUANTITY_WITH_GUID inside INVENTORY_GET_INVENTORY_ITEM..IS_EQUIPPED [RDR2 same native: _GET_ITEM_ROLE_MAX_LEVEL_COUNT] "
}
```
