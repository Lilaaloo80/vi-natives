---
ns: PLAYER
aliases: ["_GET_HAS_PLAYER_DISCOVERED_ENTITY"]
confidence: rage.tools r1-medium
---
## _GET_IS_BLOCKED_ENTITY_FOR_PLAYER_TARGETING

```c
// 0x17E941E849DD4541
BOOL _GET_IS_BLOCKED_ENTITY_FOR_PLAYER_TARGETING(Player player, Entity p1);
```

## Parameters
* **player**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FF880",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Tests list +0xAC/+0xB0 of comp +0x10E8 that _SET_BLOCK_ENTITY_FOR_PLAYER_TARGETING (0x4FBF) fills; same list as next _GET_IS_BLOCKED_VEHICLE_FOR_PLAYER_TARGETING. Sorts ...Interaction<x<IsBlockedVehicle. Was DISCOVERED_ENTITY."
}
```
