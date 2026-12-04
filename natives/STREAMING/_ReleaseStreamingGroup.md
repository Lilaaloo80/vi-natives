---
ns: STREAMING
aliases: ["_REMOVE_ALL_RACE_CHECKPOINTS", "_REMOVE_ACTIVE_SLOT"]
confidence: rage.tools iter2-medium
---
## _RELEASE_STREAMING_GROUP

```c
// 0x4D28C916FF0C513B
BOOL _RELEASE_STREAMING_GROUP(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C10930",
 "calls": 13,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Same slot array 0x147c30a88: if loaded (state==2) drops refcount +0x60 and on last ref frees the request list, state +0x38=0. Race cleanups release ids 1..4 next to TEXT_BLOCK_DELETE. Twin of _LOAD_STREAMING_GROUP_ASYNC."
}
```
