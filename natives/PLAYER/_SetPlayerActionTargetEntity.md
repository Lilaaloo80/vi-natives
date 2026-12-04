---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _SET_PLAYER_ACTION_TARGET_ENTITY

```c
// 0x6462C1BE6BD5B700
void _SET_PLAYER_ACTION_TARGET_ENTITY(Hash type, Entity p1, Any flags);
```

## Parameters
* **type**:
* **p1**:
* **flags**:

## Research
```json
{
 "rva": "0x04507B70",
 "calls": 17,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "FUN_144510f50 resolves the entity (FUN_140350170) and calls FUN_1436d6690(interaction library, hash, entity, hi, lo), the entity twin of 0x6176; scripts pass (0x35BF351F/0x5D040C4D, prop or ped, 0)"
}
```
