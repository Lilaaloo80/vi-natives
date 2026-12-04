---
ns: DATAFILE
aliases: ["PARSEDDATA_TRY_GET_BOOL", "_PARSEDDATA_VALUE_GET_ANY"]
confidence: rage.tools estimate low
---
## _PARSEDDATA_TRY_GET_ANY

```c
// 0xEE789FBD9C38EDF3
BOOL _PARSEDDATA_TRY_GET_ANY(int p0, Hash p1, Any* p2, int p3);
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
 "rva": "0x03CD50C0",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: find file/node then read entry type 5 (string-table ptr), 3 (int) or 2 (float) as 64-bit into *out; wrapper Method_7 returns it or default. Must sort < TRY_GET_BOOL; UNLOAD_FILE before it breaks order."
}
```
