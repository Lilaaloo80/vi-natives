---
ns: PLAYER
aliases: ["_REGISTER_UNUSED_STORY_TIME_EVENT", "_REGISTER_TRACKED_STATE_CHANGE"]
confidence: rage.tools iter2-stub
---
## _RELAY_TRACKED_STATE_CHANGE

```c
// 0x52BAA7CC38F38D5B
void _RELAY_TRACKED_STATE_CHANGE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04505370",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Stub: empty body in this build. story000 passes a tracked field's new value (0/1/2) right after its change callback. Renamed to keep rva order after _REGISTER_WORLD_TRIGGER_FROM_STRUCT and before _REMOVE_ALL_*."
}
```
