---
ns: DATAFILE
aliases: ["PARSEDDATA_TRY_GET_STRING"]
confidence: rage.tools iter2-medium
---
## _PARSEDDATA_TRY_GET_HASH

```c
// 0x3D4A679EFA8D90BC
BOOL _PARSEDDATA_TRY_GET_HASH(int p0, Hash p1, Any* p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x03CD5240",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Same lookup, copies raw 32-bit dword at entry+4 into *out; wrapper Method_6 returns it as uint, read with Hash(\"val\"). Sorts TRY_GET_GUID < HASH < INT64 < INT like its siblings."
}
```
