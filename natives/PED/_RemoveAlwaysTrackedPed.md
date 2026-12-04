---
ns: PED
aliases: ["_REMOVE_ALWAYS_UPDATE_PED"]
confidence: rage.tools estimate low
---
## _REMOVE_ALWAYS_TRACKED_PED

```c
// 0xEA9F883BDDE03F25
BOOL _REMOVE_ALWAYS_TRACKED_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C10A90",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: removes ped pool handle from the same list 0x147b942c0 that CBB3 ADD fills (memmove, count-1), returns whether it was listed; dirtracerfinale cleanup on 4 peds. Window REMOVE_ALL_SHOCKING_EVENTS..REMOVE_DECALS_FROM_OBJECT."
}
```
