---
ns: MISC
aliases: ["_TRY_GET_LOCATION_ATTRIBUTE"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_ATTRIBUTE_INT

```c
// 0xC6396759E4A85D45
BOOL _TRY_GET_LOCATION_ATTRIBUTE_INT(int p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04509AD0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Store *0x149e25720+0x30 table +0x08: bsearch attribute key then int id, writes 4 bytes (also key 0xCED85689) to out, true if found; script Method_4 returns it or default. Int-keyed twin of _TRY_GET_INSTANCE_ATTRIBUTE_*; type order matches rva."
}
```
