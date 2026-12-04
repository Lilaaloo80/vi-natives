---
ns: STATS
aliases: ["_STAT_LOG_EVENT_INT64", "_STAT_RECORD_CASH_EARNED"]
confidence: rage.tools estimate low
---
## _STAT_LOG_MONEY_EARNED

```c
// 0x591D551A3AEFC4CC
void _STAT_LOG_MONEY_EARNED(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044641C0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: posts stats event 0xe3 (hash, int64) via 1433283e0; introprologue (0x9858A1A4, 2000), shared per-item sell_shop_default price; same key as _STAT_LOG_ELAPSED_TIME; sale twin 0x7696 sorts after it."
}
```
