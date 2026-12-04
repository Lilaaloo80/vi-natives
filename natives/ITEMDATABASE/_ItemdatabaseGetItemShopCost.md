---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_ITEM_SET_ENTRY"]
confidence: rage.tools iter2-medium
---
## _ITEMDATABASE_GET_ITEM_SHOP_COST

```c
// 0xD69755B93B2427DE
BOOL _ITEMDATABASE_GET_ITEM_SHOP_COST(Hash p0, int p1, Any* p2, int p3, int p4, Hash p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Return value

## Research
```json
{
 "rva": "0x03E8DA70",
 "calls": 35,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Shares the acquire-cost core with _GET_ACQUIRE_COST_BY_INDEX; quantity!=0 applies price modifiers and scales amounts; builds cost struct 0xC66227DC as GET_ITEM_SHOP_OVERRIDE_INFO does; shops pick cost_shop_default. Window SET_ENTRIES..SHOP_OVERRIDE"
}
```
