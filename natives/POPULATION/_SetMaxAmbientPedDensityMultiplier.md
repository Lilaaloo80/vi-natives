---
ns: POPULATION
aliases: ["_SET_MAX_POPULATION_SPAWN_MULTIPLIER"]
confidence: rage.tools iter2-medium
---
## _SET_MAX_AMBIENT_PED_DENSITY_MULTIPLIER

```c
// 0x370CEFE995818886
void _SET_MAX_AMBIENT_PED_DENSITY_MULTIPLIER(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04506C90",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Stores float to 0x146d31b58 only if 0..1; ped spawn budget 0x140040610 = (min(budget, ped pool size) - count) * min(b58, popcycle density). worldevents flag 0x400 beside SET_AMBIENT_VEHICLE_RANGE_MULTIPLIER_THIS_FRAME."
}
```
