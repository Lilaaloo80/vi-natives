---
ns: POPULATION
aliases: ["_SET_DENSITY_MULTIPLIER_FOR_CATEGORY_4"]
confidence: rage.tools estimate low
---
## _SET_DENSITY_SCALE_3

```c
// 0x281F2AEA2300C516
void _SET_DENSITY_SCALE_3(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD64A0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 0x143b6e4c0(4, f) clamps 0..1 into ped population category scale array 0x149274020 slot 4; worldevents flag 0x800 sets it with slots 3 and 5. Category meaning unknown; suffix is rva order, not slot."
}
```
