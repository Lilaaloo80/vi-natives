---
ns: MISC
aliases: ["TUNABLE_GET_ENUM_HASH"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_ATTRIBUTE_BOOL

```c
// 0xB0376315DFDECD2D
BOOL _TRY_GET_LOCATION_ATTRIBUTE_BOOL(int p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04509950",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Store *0x149e25720+0x30 table +0x50: bsearch attribute key then int id, writes byte value to out, true if found; script Method_9 returns it or default. Int-keyed twin of _TRY_GET_INSTANCE_ATTRIBUTE_*; type order matches rva."
}
```
