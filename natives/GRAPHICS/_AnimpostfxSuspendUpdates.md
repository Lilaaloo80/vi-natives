---
ns: GRAPHICS
aliases: ["_APPLY_FLOCK_SUPPRESSION", "_ANIMPOSTFX_SUSPEND_ENTITY_EFFECTS"]
confidence: rage.tools estimate low
---
## _ANIMPOSTFX_SUSPEND_UPDATES

```c
// 0x36A2FD5E51462329
void _ANIMPOSTFX_SUSPEND_UPDATES(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C05770",
 "calls": 13,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: (bool) -> global byte 0x14ab76778 that makes the per-frame update skip the active animpostfx list 0x14ab76268 (the list GET_USINGNIGHTVISION reads). Scripts set 1/0 in enter/exit pairs. Subblock boundary after _ANIMPOSTFX_SET_TARGET_ENTITY."
}
```
