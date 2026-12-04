---
ns: TASK
confidence: rage.tools estimate low
---
## _CREATE_ANIM_CLIP_NODE

```c
// 0xBEE6BB07F211EB2A
Any _CREATE_ANIM_CLIP_NODE(Hash p0, float p1, int p2, int p3, int p4, BOOL p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Return value

## Research
```json
{
 "rva": "0x04952E40",
 "calls": 3,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "LOW: 14172c8a0 builds a 0x50 node (vtable 14669b950) with 4 values, wraps it with the hash (wrapper 1466978a0) into pool 0x149fed5d8; anim scripts hand it to Method_18(net,0xF8730DE0,node) like 0x2D63's dictionary clip"
}
```
