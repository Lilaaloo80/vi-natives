---
ns: MAP
confidence: rage.tools estimate low
---
## _COMPLETE_POI_VISIT

```c
// 0x29CCF77C6C3D946A
void _COMPLETE_POI_VISIT(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0445CF80",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: under lock 147bd78e0 finds the 64-bit key in map 147bd79a8 and erases its entry, the remove twin of 0x24F4. shared.cs calls it on stored keys before _SYNC_STOP_* cleanup. Window COLLECTABLE_INCREMENT_NUM_TURNED_IN..CREATE_*; verb a guess."
}
```
