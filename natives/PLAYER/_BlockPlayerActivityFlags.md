---
ns: PLAYER
aliases: ["SET_DISABLE_PLAYER_AUTO_VAULT", "_BLOCK_PLAYER_ACTIVITY"]
confidence: rage.tools iter1-medium
---
## _BLOCK_PLAYER_ACTIVITY_FLAGS

```c
// 0xCB97AF87361838B0
void _BLOCK_PLAYER_ACTIVITY_FLAGS(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FCBA0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "14451bea0 ORs bitmask param into *(u32*)(0x14a94b7a8+0x178) on SP protagonist/player manager; directly paired with 0xC0A4 (_UNLOCK_PLAYER_ACTIVITY_FLAGS) clearing &=~flags (shared.story000.cs:41342/41356 pass 2048). Not a NETWORK native; Attach..Can/Change."
}
```
