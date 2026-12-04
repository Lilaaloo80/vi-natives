---
ns: MISC
aliases: ["TUNABLE_GET_INT_HASH"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_ATTRIBUTE_HASH

```c
// 0x838FC95D5910AAFA
BOOL _TRY_GET_LOCATION_ATTRIBUTE_HASH(int p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04509A70",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Store *0x149e25720+0x30 table +0x20: bsearch attribute key then int id, writes 4 bytes, (uint) default to out, true if found; script Method_6 returns it or default. Int-keyed twin of _TRY_GET_INSTANCE_ATTRIBUTE_*; type order matches rva."
}
```
