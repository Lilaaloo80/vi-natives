---
ns: PLAYER
aliases: ["_GET_HAS_PLAYER_DISCOVERED_VEHICLE"]
confidence: rage.tools iter2-medium
---
## _GET_IS_BLOCKED_VEHICLE_FOR_PLAYER_TARGETING

```c
// 0x5592CCAF054A92DA
BOOL _GET_IS_BLOCKED_VEHICLE_FOR_PLAYER_TARGETING(Player p0, Vehicle p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FF900",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Duplicate of 0x17E9: tests the +0xAC/+0xB0 handle list of comp +0x10E8 that 0x4FBF (_SET_BLOCK_ENTITY_FOR_PLAYER_TARGETING) fills; gamemodes calls it only when IS_ENTITY_A_VEHICLE. Sorts 0x17E9 < x < _GET_IS_DISCOVERED.."
}
```
