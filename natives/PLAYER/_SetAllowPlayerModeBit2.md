---
ns: PLAYER
aliases: ["_SET_BLOCK_PLAYER_CLIMBING"]
confidence: rage.tools estimate low
---
## _SET_ALLOW_PLAYER_MODE_BIT_2

```c
// 0xE6402D985973A366
void _SET_ALLOW_PLAYER_MODE_BIT_2(Player p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C12370",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: local player ped component +0x1068 (also holds the player/anti-grief volume list +0x50): flag word +0x10 bit 2 = toggle. Cleared with 0xC77B/0x1F25/0x9E14 beside LAW _SET_ALL_PEDS_IGNORE_PED_CRIMES; meaning of the bit unknown."
}
```
