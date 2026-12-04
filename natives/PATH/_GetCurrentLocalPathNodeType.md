---
ns: PATH
aliases: ["_GET_CURRENT_PATH_NODE_SPEED", "_GET_CURRENT_LOCAL_PATH_NODE_SPEED"]
confidence: rage.tools estimate low
---
## _GET_CURRENT_LOCAL_PATH_NODE_TYPE

```c
// 0x9DD1D317E14F1501
BOOL _GET_CURRENT_LOCAL_PATH_NODE_TYPE(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FEEA0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: node address in global 14a15e2a0 -> path region [14a9e88c0]+0xc30, 0x34-byte node, writes byte +0x2B (speed is half-float +0x24, so not speed); story000 uses value<=1 as a bit index in a safe-position flag mask"
}
```
