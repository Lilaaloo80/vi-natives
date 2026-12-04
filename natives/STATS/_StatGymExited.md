---
ns: STATS
aliases: ["_STAT_HOBBY_END"]
confidence: rage.tools estimate low
---
## _STAT_GYM_EXITED

```c
// 0x9B600506AF390D26
void _STAT_GYM_EXITED(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04463B00",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: posts message 0xcc with the gym hash on leaving, next to DEACTIVATE_GOAL_CONTEXT, REMOVE_BLIP and _REMOVE_AREA; twin of _STAT_GYM_ENTERED (0xcb). Must sort after EXERCISE_STARTED and before _STAT_HUMAN_ATTRIBUTE_CHANGED"
}
```
