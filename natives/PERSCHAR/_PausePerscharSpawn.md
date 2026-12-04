---
ns: PERSCHAR
aliases: ["_PED_DISABLE_PERSCHAR_SPAWNING", "_PAUSE_PERSCHAR_BY_HASH"]
confidence: rage.tools iter2-medium
---
## _PAUSE_PERSCHAR_SPAWN

```c
// 0x42C4796C12979D28
void _PAUSE_PERSCHAR_SPAWN(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD2BE0",
 "calls": 197,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "By-hash inverse of _ALLOW_PERSCHAR_SPAWN: sets byte +0x1a0 = 1 over the node tree and cancels the pending ped spawn request (1405876f0). Called before _DISABLE_PERSISTENT_CHARACTER. Sorts _PAUSE_ALL_PERSCHAR_SPAWNING < x."
}
```
