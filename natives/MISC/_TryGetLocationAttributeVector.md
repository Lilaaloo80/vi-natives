---
ns: MISC
aliases: ["TUNABLE_GET_TEXT_LABEL_HASH"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_ATTRIBUTE_VECTOR

```c
// 0xBB8624235B4B2E37
BOOL _TRY_GET_LOCATION_ATTRIBUTE_VECTOR(int p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04509B90",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Store *0x149e25720+0x30 table +0x68: bsearch attribute key then int id, writes 2 cells, 2-cell default to out, true if found; script Method_11 returns it or default. Int-keyed twin of _TRY_GET_INSTANCE_ATTRIBUTE_*; type order matches rva."
}
```
