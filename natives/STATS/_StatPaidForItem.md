---
ns: STATS
aliases: ["_STAT_PURCHASE_ITEM", "_STAT_RECORD_PURCHASE_COST"]
confidence: rage.tools estimate low
---
## _STAT_PAID_FOR_ITEM

```c
// 0xC9DF3FBD9F04C379
void _STAT_PAID_FOR_ITEM(Hash p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04464420",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: posts event 0xd7 (hash,int64,int,0) via 1433262f0; shared shop buy maps item type to category hash, passes qty*unit price and f_C0. Noun forced by order ObjectiveSucceeded..PartnerActivityStart."
}
```
