---
ns: PLAYER
aliases: ["_SUPPRESS_PED_AMBIENT_REACTIONS"]
confidence: rage.tools estimate low
---
## _SUBSCRIBE_PED_TO_INTERACTIVE_FOCUS

```c
// 0x1FA587E85DE97A2A
void _SUBSCRIBE_PED_TO_INTERACTIVE_FOCUS(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04509410",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: under the interactive-focus lock 0x1478b1e78 appends {ped id, coords, game time, bool} to a 32-slot table, applies focus preset (141be50c0, shared with REGISTER_GENERIC_INTERACTIVE_FOCUS), posts event 0x284, covers vehicle occupants."
}
```
