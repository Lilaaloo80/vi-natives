---
ns: MISC
aliases: ["_READ_TERRITORY_EVENT_TIME", "_READ_COMPOUND_VALUE"]
confidence: rage.tools iter2-medium
---
## _READ_COMPOUND_EVENT_TIME

```c
// 0xE96C16314B175F9B
int _READ_COMPOUND_EVENT_TIME(int p0, Hash p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C10160",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Linear search of 16-byte (compound,key,subKey,value) table 0x147bd1c60 that _WRITE_TERRITORY_EVENT_TIME fills and _CLEAR_COMPOUND_EVENT_TIMES empties; returns value or -1; scripts test != -1 and 'count' > 0"
}
```
