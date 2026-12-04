---
ns: STREAMING
aliases: ["_LOAD_STAGE_ASYNC"]
confidence: rage.tools iter2-medium
---
## _LOAD_STREAMING_GROUP_ASYNC

```c
// 0x0DD97259FFBCB442
Any _LOAD_STREAMING_GROUP_ASYNC(int p0, Any p1, Any p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C0F580",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Slot id indexes 0x68-byte array 0x147c30a88: bumps refcount +0x60, state +0x38=1, streams its hash list; returns completed Task when state==2 else registers async waiter. Races await ids 1..4. Twin of 0x4D28. Noun inferred."
}
```
