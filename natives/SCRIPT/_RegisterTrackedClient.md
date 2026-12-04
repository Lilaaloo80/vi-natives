---
ns: SCRIPT
aliases: ["POP_PLAYER_PENDING_EVENT"]
confidence: rage.tools estimate low
---
## _REGISTER_TRACKED_CLIENT

```c
// 0xAA91E3E128F036AA
Any _REGISTER_TRACKED_CLIENT();
```

## Return value

## Research
```json
{
 "rva": "0x04505260",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: FUN_141aa66f0 returns the current thread's object from list 147bc4e28 or bumps counter 147bc4e50 and creates one; shared.cs keeps it in a global wrapper and later frees it with 0x49FA; between _CALLBACK and _CONTEXT_KEY"
}
```
