---
ns: STATS
aliases: ["_STAT_PURCHASE_VALUE", "_STAT_RECORD_PURCHASE_TOTAL"]
confidence: rage.tools estimate low
---
## _STAT_PAID_IN_CASH

```c
// 0x7DD4B79896E5E480
void _STAT_PAID_IN_CASH(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04464470",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: posts event 0x98 via 143332c40; shared passes negated sum of two currency_cash costs (0xDC73FF17 for food/drink tagged items, or p0.f_18). Noun forced by order between _STAT_PAID_FOR_ITEM and Partner."
}
```
