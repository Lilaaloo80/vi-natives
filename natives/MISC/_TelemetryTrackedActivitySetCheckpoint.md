---
ns: MISC
aliases: ["_TELEMETRY_SHOP_PURCHASE", "_TELEMETRY_TRACKED_ACTIVITY_SET_STATE"]
confidence: rage.tools iter2-medium
---
## _TELEMETRY_TRACKED_ACTIVITY_SET_CHECKPOINT

```c
// 0x2976017DD7C00020
void _TELEMETRY_TRACKED_ACTIVITY_SET_CHECKPOINT(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CB180",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(Guid,int) stores the int in the telemetry context and posts event 0x1207F876 'checkpoint' when it changes, then makes the Guid the current tracked activity if it matches; scripts pass the thread Guid and their new stage; before TRACKED_ACTIVITY_STOP"
}
```
