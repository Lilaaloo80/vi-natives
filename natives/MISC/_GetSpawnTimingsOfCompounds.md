---
ns: MISC
aliases: ["_GET_STATE_OF_ALL_TERRITORIES", "_GET_STATE_OF_COMPOUND_SYSTEM"]
confidence: rage.tools estimate low
---
## _GET_SPAWN_TIMINGS_OF_COMPOUNDS

```c
// 0x8F3A432BAA08CFCE
BOOL _GET_SPAWN_TIMINGS_OF_COMPOUNDS(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0C700",
 "calls": 12,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: copies 24 bytes (3 cells) from global 0x147bd1bb0 beside the compound tables, returns 1; scripts read f_C/f_10 as durations against base-year seconds. Must sort between _GET_SKY_TIME_OF_DAY and _GET_SPAWNED_ENTITY."
}
```
