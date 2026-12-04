---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _RESET_PLAYER_ACTIVE_CHARACTER_STATE

```c
// 0xCBF2E7041A83E514
void _RESET_PLAYER_ACTIVE_CHARACTER_STATE(int player);
```

## Parameters
* **player**:

## Research
```json
{
 "rva": "0x04505AD0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(player): finds the player character record, restores 237 table entries via the config-flag setter, clears task bits, resets melee/injured state; shared.cs calls it with _GET_PLAYER_ID_FROM_PLAYER_CHARACTER_HASH"
}
```
