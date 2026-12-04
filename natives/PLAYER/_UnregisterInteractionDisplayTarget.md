---
ns: PLAYER
aliases: ["_UNREGISTER_INTERACTION_DISPLAY_BLIP", "_UNREGISTER_INTERACTION_FOR_LOCAL_PLAYER"]
confidence: rage.tools estimate low
---
## _UNREGISTER_INTERACTION_DISPLAY_TARGET

```c
// 0xA39FA4DD3F91F338
void _UNREGISTER_INTERACTION_DISPLAY_TARGET(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0450A730",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: same folded body as 0xFFE8 (target from id via 14092ea70, UI/waypoint manager under lock +0xd48); shared.cs calls this when no owner is given; sits between UNREGISTER_INTERACTION_COMPLETION_CALLBACK and _GROUP."
}
```
