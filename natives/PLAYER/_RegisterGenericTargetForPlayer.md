---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _REGISTER_GENERIC_TARGET_FOR_PLAYER

```c
// 0x45CF7A3B32D3D988
BOOL _REGISTER_GENERIC_TARGET_FOR_PLAYER(int player, Entity p1);
```

## Parameters
* **player**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04504B70",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "FUN_1445147c0 adds the entity once to the target list at player component +0x10e0 (find FUN_1440f8ed0, shared with _UNMARK_ENTITY_AS_PLAYER_TARGET) and returns success; scripts pass GET_PLAYER_INDEX and an object/ped."
}
```
