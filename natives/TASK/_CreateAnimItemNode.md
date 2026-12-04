---
ns: TASK
confidence: rage.tools estimate low
---
## _CREATE_ANIM_ITEM_NODE

```c
// 0xF4D1B81FBD5CBDE4
Any _CREATE_ANIM_ITEM_NODE(int p0, float p1, int p2, BOOL p3, BOOL p4, int p5);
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
 "rva": "0x04953110",
 "calls": 6,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "LOW: 141d005a0 builds a 0x80 node (vtable 14669c498) keyed by the anim item id, weight clamped to 1.0, values at +0x50..+0x73, wrapped into pool 0x149fed5d8; scripts pass item ids with blend 0.125 to Method_18. Peers _SELECT_ANIM_ITEM"
}
```
