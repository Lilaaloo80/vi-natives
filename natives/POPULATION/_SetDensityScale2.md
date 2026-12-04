---
ns: POPULATION
aliases: ["_SET_DENSITY_MULTIPLIER_FOR_CATEGORY_THIS_FRAME"]
confidence: rage.tools estimate low
---
## _SET_DENSITY_SCALE_2

```c
// 0x4B7555797DC86C67
void _SET_DENSITY_SCALE_2(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD6450",
 "calls": 17,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: clamps 0..1 into category scale array 0x149274020 slot 6; missions set 0 during activity, 1.0 on cleanup; coastguardraid ties it to SET_RANDOM_BOATS. Category meaning unknown; suffix is rva order, not slot."
}
```
