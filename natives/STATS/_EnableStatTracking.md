---
ns: STATS
aliases: ["_ENQUEUE_ITEM_REFRESH", "_ENABLE_STATS_FORCE_FLUSH"]
confidence: rage.tools iter2-medium
---
## _ENABLE_STAT_TRACKING

```c
// 0x90A63DCA0338789C
void _ENABLE_STAT_TRACKING();
```

## Research
```json
{
 "rva": "0x0445D570",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Sets byte 1485687c0 = 1, the flag _IS_STAT_TRACKING_ENABLED returns and the stats message queue gates on; twin of _DISABLE_STAT_TRACKING (3DEF); clubvideo/introprologue re-enable it in cleanup; sorts EnableJunction..EnableSwitch"
}
```
