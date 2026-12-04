---
ns: STATS
aliases: ["_STAT_HUNTER_PAYMENT"]
confidence: rage.tools iter2-medium
---
## _STAT_HUNTER_PED_SOLD

```c
// 0x0D26F145E9363803
void _STAT_HUNTER_PED_SOLD(Ped p0, Ped p1, int p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04463C00",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "Same sale post as _STAT_HUNTER_ITEM_SOLD (14447cb40/143334dc0) but the item is a resolved ped (model gated) mapped to its tracker id; a hunting script sells a carcass for its sell_shop_default price. Sorts after ITEM_SOLD, before _STAT_HUSTLE_RESULT."
}
```
