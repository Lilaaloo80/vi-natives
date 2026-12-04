---
ns: PLAYER
aliases: ["_SPECIAL_ABILITY_SET_ACTIVATE"]
confidence: rage.tools iter1-medium
---
## _SPECIAL_ABILITY_ACTIVATE

```c
// 0xD4EA5753445EBFF9
void _SPECIAL_ABILITY_ACTIVATE(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045091D0",
 "calls": 32,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x045091D0->FUN_14450f6e0: official GTA5 PLAYER::SPECIAL_ABILITY_ACTIVATE; resolves Ped + slot (matching IS_SPECIAL_ABILITY_ACTIVE 3-cell sig), gets ability slot +0x70+slot*8 (FUN_141248370), calls activate vfunc +0x70; 32 calls; fits SIMULATE..START_PLAYER_TELEPORT. [skeptic: Takes a 2-cell Ped plus slot (3 cells) whe"
}
```
