---
ns: STATS
aliases: ["_DISPATCH_PENDING_ITEM_REFRESH", "_DISPATCH_STATS_FORCE_FLUSH"]
confidence: rage.tools iter2-medium
---
## _DISABLE_STAT_TRACKING

```c
// 0x3DEF4CA9E27DFDD0
void _DISABLE_STAT_TRACKING();
```

## Research
```json
{
 "rva": "0x0445D300",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Clears byte 1485687c0 that _IS_STAT_TRACKING_ENABLED returns and the message queue gates on; if it was set, raises stats service 14a922f98 +0x2032 (flush); twin of 90A6; clubvideo/introprologue call it at setup, 90A6 at cleanup"
}
```
