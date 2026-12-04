---
ns: MISC
aliases: ["GET_STRING_HASH"]
confidence: rage.tools estimate low
---
## _GET_STAT_HASH_KEY

```c
// 0x7E79460914D3E425
int _GET_STAT_HASH_KEY(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E87C30",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 32-bit typed-hash function, namespace slot 4 (table 1499fed18; 0x14/0x17/0x18 are script method/event/enum names); native.cs wraps it as a typed-hash constructor. Slot noun is a guess; sorts GET_SNOW_LEVEL<x<_GET_STATUS_OF_REQUEST_IN_SLOT."
}
```
