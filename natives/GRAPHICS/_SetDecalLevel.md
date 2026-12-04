---
ns: GRAPHICS
confidence: rage.tools iter2-medium
---
## _SET_DECAL_LEVEL

```c
// 0xE333698E8BDBB680
void _SET_DECAL_LEVEL(int p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C12C70",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(decal id from _ADD_DECAL_WITH_PARAMS, float): validates the handle, clamps to [0,1], writes +0x88 of each 0x290-byte decal record with that id; scripts raise it monotonically 0->1 and set 1.0 before dropping the id"
}
```
