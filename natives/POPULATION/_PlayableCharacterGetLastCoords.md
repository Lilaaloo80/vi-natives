---
ns: POPULATION
confidence: rage.tools estimate low
---
## _PLAYABLE_CHARACTER_GET_LAST_COORDS

```c
// 0x42FA75E5B4CCD887
Vector3 _PLAYABLE_CHARACTER_GET_LAST_COORDS(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD3560",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: placement manager DAT_14a4b9c50 slot 1 (facing slot of 0x306A/0xBAC8): returns vec +0x270, writes int +0x2a4 to out; slot-1 twin of 0x09A6. story000 partner placement. Prefix kept, must sort before POPULATION_*."
}
```
