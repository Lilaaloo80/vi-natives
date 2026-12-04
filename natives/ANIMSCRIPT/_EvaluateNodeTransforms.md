---
ns: ANIMSCRIPT
aliases: ["_FILL_VECTOR_ARRAY_FROM_PAIR"]
confidence: rage.tools estimate low
---
## _EVALUATE_NODE_TRANSFORMS

```c
// 0x6F5B59BCB9B49AD4
void _EVALUATE_NODE_TRANSFORMS(Any* p0, Any* p1, Any* p2, float p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x03ED6F50",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: dirties the out array's heap page, then 143ED6FF0 walks node entries (type byte 0..4) doing weighted vector/quaternion blends into the out array. No sort window, no script call site found; noun a guess."
}
```
