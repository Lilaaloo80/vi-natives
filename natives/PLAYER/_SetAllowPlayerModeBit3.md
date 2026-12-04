---
ns: PLAYER
aliases: ["_SET_BLOCK_PLAYER_CROUCHING"]
confidence: rage.tools estimate low
---
## _SET_ALLOW_PLAYER_MODE_BIT_3

```c
// 0x1F25C3E7BBDD3228
void _SET_ALLOW_PLAYER_MODE_BIT_3(Player p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C123C0",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: same +0x1068 component flag word of the local player, bit 3 = toggle; always 0 in the shared.cs mode switches beside 0xE640/0x9E14/0xC77B. Placeholder noun kept so the four setters stay in executable order."
}
```
