---
ns: STATS
aliases: ["_STATS_SET_DEBUG_ENABLED"]
confidence: rage.tools iter2-stub
---
## _STAT_SET_GOAL_CONTEXT_ACTIVE

```c
// 0x22844F89B113115E
void _STAT_SET_GOAL_CONTEXT_ACTIVE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04464980",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Stub: handler only takes and releases the script lock; shared.cs calls it with 0 and 1 beside _REGISTER_GOAL_CONTEXT_CALLBACKS. Window STAT_SET_CHEAT_IS_ACTIVE..STOP_PLAYER_SWITCH, before _STATS_ACTIVITY_CANCEL; noun a placeholder."
}
```
