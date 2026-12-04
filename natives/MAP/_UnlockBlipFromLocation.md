---
ns: MAP
aliases: ["_UNBIND_BLIP_FROM_PLAYER_RECORD", "_UNLOCK_BLIP_LOCATION"]
confidence: rage.tools estimate low
---
## _UNLOCK_BLIP_FROM_LOCATION

```c
// 0x6FB943AA32795E6E
void _UNLOCK_BLIP_FROM_LOCATION(Hash p0, Blip p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0450A460",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: remove twin of 0xD53B: same waypoint component and hash-keyed record, swap-removes the blip from its int list. Called from the struct Method_7 that mirrors D53B's Method_6. UNLOCK forced by UnloadScriptHandle..UnlockPlayer order."
}
```
