---
ns: MISC
aliases: ["_TELEMETRY_SHOP_VIEW_ITEM"]
confidence: rage.tools iter2-medium
---
## _TELEMETRY_TRACKED_ACTIVITY_SWITCH

```c
// 0x9904591EFCC89B2E
void _TELEMETRY_TRACKED_ACTIVITY_SWITCH(Entity p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CB240",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(Guid,value) sets the context's tracked activity (145ac0360, same call STOP makes with zero) and caches the Guid + its event id as current; zero Guid clears; script helper calls it only when the new activity outranks the current one"
}
```
