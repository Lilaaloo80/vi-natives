---
ns: ANIMSCRIPT
confidence: rage.tools estimate low
---
## _ANIMSCRIPT_SET_VECTOR_PARAMS

```c
// 0x25AB2756110D7FD8
void _ANIMSCRIPT_SET_VECTOR_PARAMS(Any* p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03182AB0",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: same (ptr,count) walk of 0x20-byte entries as 0xC42E but copies the full 16-byte vector into the param bank (144e58690 -> 144daae90) with index/flag bytes. Twin of 0xC42E; unsorted block, no window."
}
```
