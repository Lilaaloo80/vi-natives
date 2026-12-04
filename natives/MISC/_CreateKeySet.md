---
ns: MISC
confidence: rage.tools estimate low
---
## _CREATE_KEY_SET

```c
// 0x62B782D3EC007F84
Any _CREATE_KEY_SET(Any* p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03ED6F10",
 "calls": 23,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 140d6a0d0 copies count 16-byte entries (64-bit hash with halves swapped plus a type byte), builds a 0x48-byte container and wraps it as a script object from pool 1498fa550; returns the handle. No window; 23 calls in one undecompiled program."
}
```
