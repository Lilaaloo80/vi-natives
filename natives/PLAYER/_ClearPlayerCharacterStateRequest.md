---
ns: PLAYER
aliases: ["_SET_CHARACTER_RELATIONSHIP_SLOT"]
confidence: rage.tools exe-ghidra-medium
---
## _CLEAR_PLAYER_CHARACTER_STATE_REQUEST

```c
// 0xCCFB5B184D9361EA
void _CLEAR_PLAYER_CHARACTER_STATE_REQUEST(Hash character, int slot, Hash reason);
```

## Parameters
* **character**:
* **slot**:
* **reason**:

## Research
```json
{
 "rva": "0x044FD680",
 "calls": 689,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(character, slot, hash): finds the character record (SharedBy32) and erases key (current script, hash) from request slot via FUN_1419d0a70, the reason-keyed map of SET_ENTITY_VISIBLE etc.; scripts clear the stored character after it"
}
```
