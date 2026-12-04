---
ns: PHYSICS
confidence: rage.tools iter1-medium
---
## _ROPE_SET_LENGTH

```c
// 0x1201450B0E4B25BA
void _ROPE_SET_LENGTH(Entity p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04461BA0",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x04461BA0->0x0447f650 resolves 2-cell rope (0x14447f6b0), converts Cells5 distance spec (0x14447f6f0), applies via 0x140a83ca0(rope,end,spec,0) (4/0). bankheistprepcartelkidnap.cs:33692 passes func_01AE11(2.0f),0; not 2-cell ROPE_FORCE_LENGTH. Sorts after _ROPE_SET_ENTITY."
}
```
