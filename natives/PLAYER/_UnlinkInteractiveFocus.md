---
ns: PLAYER
aliases: ["_UNREGISTER_INTERACTIVE_FOCUS", "_UNLOAD_REFERENCED_HANDLE"]
confidence: rage.tools estimate low
---
## _UNLINK_INTERACTIVE_FOCUS

```c
// 0x0F47A25C1177B3F4
void _UNLINK_INTERACTIVE_FOCUS(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0450A3C0",
 "calls": 1739,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: releases a ref-counted id in the interactive-focus pools 0x149e24f58/60 (lock 0x1478b1e78, shared with _REGISTER_*_INTERACTIVE_FOCUS) and zeroes the variable; 1739 cleanup calls guarded by _GET_LOCAL_PLAYER_INTERACTIVE_FOCUS_EXISTS."
}
```
