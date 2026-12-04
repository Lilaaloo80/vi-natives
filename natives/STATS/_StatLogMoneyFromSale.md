---
ns: STATS
aliases: ["_STAT_LOG_EVENT_VALUE", "_STAT_MONEY_ADD_SALE"]
confidence: rage.tools r1-medium
---
## _STAT_LOG_MONEY_FROM_SALE

```c
// 0x76964E85722C83E5
void _STAT_LOG_MONEY_FROM_SALE(Hash stat, int64 amount);
```

## Parameters
* **stat**:
* **amount**:

## Research
```json
{
 "rva": "0x04464210",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Posts (hash, int64) to stat queue 148568a78, twin of _STAT_LOG_MONEY_EARNED; same key 0x9858A1A4 with a sell_shop_default price. MONEY_ADD_SALE broke LogMoneyEarned<x<MinigameAward; the third blind reading's name fits."
}
```
