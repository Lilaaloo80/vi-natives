---
ns: PED
confidence: rage.tools estimate low
---
## _ADD_ALWAYS_TRACKED_PED

```c
// 0xCBB3608EE82081CE
BOOL _ADD_ALWAYS_TRACKED_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C04290",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: appends ped pool handle to global growable list 0x147b942c0 (count +bc), false if already listed; a ped-gathering pass (0x1451ac390) always walks that list. Twin of EA9F REMOVE. Cops in dirtracerfinale. Window ACTIVATE_GOAL_CONTEXT..ADD_DECAL."
}
```
