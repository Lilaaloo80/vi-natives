---
ns: OBJECT
aliases: ["_DOOR_SYSTEM_CLEAR_FORCED_OPEN_PLAYER", "_CLEAR_PLAYER_DOOR_OPENER"]
confidence: rage.tools exe-ghidra-medium
---
## _CLEAR_PLAYER_FORCED_OPEN_DOOR

```c
// 0x14F139BAADCF40CB
void _CLEAR_PLAYER_FORCED_OPEN_DOOR(Any* door);
```

## Parameters
* **door**:

## Research
```json
{
 "rva": "0x03CCE4E0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "143cea760 resolves the door id (1417ca600, shared with _CLOSE_DOOR) and writes 0xff (no player) to record byte +0x23, marking it dirty; modpapi calls it _DOOR_SYSTEM_CLEAR_FORCED_OPEN_PLAYER. Scripts follow _CLEAR_DOOR_FLAGS_REQUEST. [RDR2 same native: _DOOR_SYSTEM_CLEAR_FORCED_OPEN_PLAYER] [RDR2 same native: _DOOR_SYS"
}
```
