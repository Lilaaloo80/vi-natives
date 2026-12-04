---
ns: MISC
aliases: ["TUNABLE_GET_STRING_HASH"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_ATTRIBUTE_STRING

```c
// 0x4E2819059500D803
BOOL _TRY_GET_LOCATION_ATTRIBUTE_STRING(int p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04509B30",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Store *0x149e25720+0x30 table +0x98: bsearch attribute key then int id, writes 8-byte pointer to out, true if found; script Method_8 returns it or default. Int-keyed twin of _TRY_GET_INSTANCE_ATTRIBUTE_*; type order matches rva."
}
```
