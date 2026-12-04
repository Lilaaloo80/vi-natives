---
ns: UIAPPS
aliases: ["_DATABINDING_ADD_ENTITY", "_DATABINDING_FETCH_DATA_ASYNC"]
confidence: rage.tools iter1-medium
---
## _PUSH_UI_NAVIGATION_ASYNC

```c
// 0x60C8B2411C930723
Any _PUSH_UI_NAVIGATION_ASYNC(Any p0, Any p1, Any p2, Any p3, Any p4);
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
 "rva": "0x044CCCF0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "1444d0fc0 wraps 3-cell UI path (142318f60), registers callback 1444d1070 on UI router 0x149e249a0 (142319060), runs 142319000 and returns Task<bool> (shared.cs:1342505). Async twin of 0xFA1D; sorts Print < Push*Async < Push* < Read."
}
```
