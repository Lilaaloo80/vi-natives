---
ns: MISC
aliases: ["TUNABLE_GET_HASH_VALUE"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_ATTRIBUTE_GUID

```c
// 0xE039897F40DCC014
BOOL _TRY_GET_LOCATION_ATTRIBUTE_GUID(int p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04509A10",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Store *0x149e25720+0x30 table +0x80: bsearch attribute key then int id, writes 16 bytes, Guid.Empty default to out, true if found; script Method_12 returns it or default. Int-keyed twin of _TRY_GET_INSTANCE_ATTRIBUTE_*; type order matches rva."
}
```
