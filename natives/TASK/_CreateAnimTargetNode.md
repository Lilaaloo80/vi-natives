---
ns: TASK
aliases: ["_CREATE_ANIM_NODE_FROM_VECTORS"]
confidence: rage.tools estimate low
---
## _CREATE_ANIM_TARGET_NODE

```c
// 0x483A2F32B3F2EC02
Any _CREATE_ANIM_TARGET_NODE(Vector3 p0, Vector3 p1, float p2, float p3, BOOL p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x04953170",
 "calls": 1,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "LOW: 142130d70 builds a 0xa0 node (vtable 14669eda8): position split into 32 m sector ints + remainder, second vector normalised as a direction, two values and a flag; anim script passes it under key 0xD5FA479C"
}
```
