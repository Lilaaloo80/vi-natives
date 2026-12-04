---
ns: MISC
aliases: ["_STOP_TRACKING_ENTITY_SET"]
confidence: rage.tools estimate low
---
## _STOP_SIMULATING_POOL_TABLE

```c
// 0x25FB18B92A6F2FE1
void _STOP_SIMULATING_POOL_TABLE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E92660",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: finds the object with this id in pool list 149dc5d20, destroys it and compacts the list; scripts call it with the 0x55BA id right after _SET_POOL_TABLE_CUE_ACTIVE(id,0). Must sort > _STOP_SCRIPT_TIMER, hence the verb form."
}
```
