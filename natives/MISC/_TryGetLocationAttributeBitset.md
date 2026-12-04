---
ns: MISC
aliases: ["TUNABLE_GET_BOOL_HASH"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_ATTRIBUTE_BITSET

```c
// 0x6537F43C1BA186C5
BOOL _TRY_GET_LOCATION_ATTRIBUTE_BITSET(int p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x045098F0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Store *0x149e25720+0x30 table +0xB0: bsearch attribute key then int id, writes 8-byte value to out, true if found; script Method_7 returns it or default. Int-keyed twin of _TRY_GET_INSTANCE_ATTRIBUTE_*; type order matches rva."
}
```
