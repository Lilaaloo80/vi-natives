---
ns: PED
aliases: ["_SET_PROFILE_HASH_FOR_PED"]
confidence: rage.tools estimate low
---
## _SET_PRESET_OUTFIT_FOR_PED

```c
// 0x047A20AA90AD25A6
BOOL _SET_PRESET_OUTFIT_FOR_PED(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BDB2C0",
 "calls": 20,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: ped component 0x20: hash must exist in the outfit preset map 14ab567b8 (_REQUEST_OUTFIT_NAMED's lookup), stored at +0x314, true on success; 0 clears. Heist scripts call it after TASK_CARRIABLE. _SET_POP_CONTROL_*<x<_SET_PROXIMITY_RANGE_FOR_PED."
}
```
