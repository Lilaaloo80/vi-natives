---
ns: POPULATION
aliases: ["GET_RANDOM_MODEL_FROM_POPULATION_SET"]
confidence: rage.tools iter2-medium
---
## _GET_POPULATION_SET_MODEL_AT_INDEX

```c
// 0x57CE93EFA49B9295
Hash _GET_POPULATION_SET_MODEL_AT_INDEX(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04501590",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Finds the set via the GET_PED_MODEL_NAME_IN_POPULATION_SET lookup, bounds index < +0x18, resolves entry +0x20 (stride 0x48) through the ped preset table and returns its model +0x118; scripts pass a random index < GET_NUM_MODELS_IN_POPULATION_SET."
}
```
