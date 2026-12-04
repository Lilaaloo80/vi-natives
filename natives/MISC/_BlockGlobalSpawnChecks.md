---
ns: MISC
confidence: rage.tools estimate low
---
## _BLOCK_GLOBAL_SPAWN_CHECKS

```c
// 0x3D9517BF6567B0CD
void _BLOCK_GLOBAL_SPAWN_CHECKS(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC6E40",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores the bool in 0x14a9e88c8 and the calling script thread id in 0x14a9e88cc (0 when false); only introprologue calls it, with 0. Noun guessed; locked BlockEntityDespawn<x<BlockPedCleanup."
}
```
