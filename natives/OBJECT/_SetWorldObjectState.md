---
ns: OBJECT
aliases: ["_SET_WEAPON_OBJECT_TRAP_STATE"]
confidence: rage.tools estimate low
---
## _SET_WORLD_OBJECT_STATE

```c
// 0xF6BA60FB7DFB224A
BOOL _SET_WORLD_OBJECT_STATE(Object p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A95380",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: 3/1; object component (slot 0xe): 0 resets stage +0x38, 1/2 set +0x10 = 0/1 and stage 1, only while stage < 5 and unbroken; returns success. survivalcompoundtrap uses it on traps. Sorts _SET_WATER_GRID_CENTRE_ENTITY < x < _SETUP_STREAMING_FOCUS."
}
```
