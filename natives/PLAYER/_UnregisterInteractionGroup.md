---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _UNREGISTER_INTERACTION_GROUP

```c
// 0xD00BBC05BA38C563
void _UNREGISTER_INTERACTION_GROUP(int group);
```

## Parameters
* **group**:

## Research
```json
{
 "rva": "0x0450A780",
 "calls": 4596,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "FUN_141761000 queues a deferred delete (FUN_1402e5b80(4)) of the handle; all 4596 calls are guarded by PLAYER._IS_INTERACTION_GROUP_VALID(h) and followed by zeroing the handle."
}
```
