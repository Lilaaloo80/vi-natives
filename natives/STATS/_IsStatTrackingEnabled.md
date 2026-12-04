---
ns: STATS
confidence: rage.tools iter2-medium
---
## _IS_STAT_TRACKING_ENABLED

```c
// 0x189AD3A2FDAB671C
BOOL _IS_STAT_TRACKING_ENABLED();
```

## Return value

## Research
```json
{
 "rva": "0x04460350",
 "calls": 9,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns byte 1485687c0, the gate _STAT_MISSION_START/_STOP/_STAT_POOL_GAME_RESET and the metric queue test before sending. Scripts build metric payloads only when true. Window IS_POINT_ON_ROAD..IS_SWITCH_READY, after scenario natives."
}
```
