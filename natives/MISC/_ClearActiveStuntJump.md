---
ns: MISC
aliases: ["_CLEAR_ACTIVE_DISPATCH"]
confidence: rage.tools estimate low
---
## _CLEAR_ACTIVE_STUNT_JUMP

```c
// 0xF5035A70634ED585
void _CLEAR_ACTIVE_STUNT_JUMP();
```

## Research
```json
{
 "rva": "0x03E82EC0",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: resets stunt-jump manager 0x1498f84c0 (deletes its entity, drops gameplay-cam flag if state 1, restores player fields, clears weather override); getaway calls it before SET_TIME_SCALE(0.35). Not dispatch. CANCEL_STUNT_JUMP would break _CHECK_* order."
}
```
