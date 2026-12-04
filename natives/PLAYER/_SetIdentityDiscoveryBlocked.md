---
ns: PLAYER
aliases: ["_SET_BLOCK_PLAYER_INTERACTION_EVENTS", "_SET_HUD_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_IDENTITY_DISCOVERY_BLOCKED

```c
// 0xE51744387071BD00
void _SET_IDENTITY_DISCOVERY_BLOCKED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x045062B0",
 "calls": 28,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes byte 0x149e24f68; its two readers (0x140532247, 0x1459365e5) skip the character-name discovery calls 0x141c475b0/0x141c47360 while set. Drug-trip/kidnap scripts set 1, clear 0; opposite of 0xA9E4. Sorts SetGameplay..<x<0xA9E4."
}
```
