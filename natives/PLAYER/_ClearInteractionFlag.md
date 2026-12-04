---
ns: PLAYER
aliases: ["_CLEAR_PLAYER_ACTION_FLAG"]
confidence: rage.tools iter2-medium
---
## _CLEAR_INTERACTION_FLAG

```c
// 0x485EF7B40D5F9D9C
void _CLEAR_INTERACTION_FLAG(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD180",
 "calls": 18,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Resolves the CPlayerAction handle (class 0xD5CBB7E8) and clears bit 3 of byte +0x8C; exact inverse of _SET_INTERACTION_FLAG (0xEDDA, +0x8C |= 0x08), named as its twin. Scripts call it after option flags, before _REGISTER_INTERACTION_ON_TRIGGERED"
}
```
