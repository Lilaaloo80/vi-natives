---
ns: TASK
aliases: ["_GET_ANIM_NODE_FROM_DICTIONARY", "_CREATE_ANIM_NODE_FROM_DICTIONARY"]
confidence: rage.tools estimate low
---
## _CREATE_ANIM_CLIP_NODE_FROM_DICTIONARY

```c
// 0x2D63BC57552DFC2E
Any _CREATE_ANIM_CLIP_NODE_FROM_DICTIONARY(Hash p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04952EA0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: 145b17990 binary-searches table 141db6650 by first hash then sub-table by second, wraps the found object with constant type 0xa8a7099a in the same wrapper as 0xBEE6; script gates it on _ARE_ANIM_ITEM_ASSETS_STREAMED"
}
```
