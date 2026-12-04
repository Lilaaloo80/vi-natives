---
ns: PERSCHAR
aliases: ["GET_SAVED_PLAYER_STATE", "_GET_POPULATION_SET_MODELS_FOR_HASHES"]
confidence: rage.tools iter2-medium
---
## _GET_PRESET_MODELS_WITH_ALL_TAGS

```c
// 0xCAD84A37FF790367
void _GET_PRESET_MODELS_WITH_ALL_TAGS(Any* p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045015F0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Gathers nonzero hashes, 143b6ec10 looks the first up in preset store 0x149e2ff18 and keeps presets having every other tag (1402f4220); writes each preset's model +0x118 into the out array; window GET_POPULATION_SET_MODEL_AT_INDEX..GET_PRESET_OF_*"
}
```
