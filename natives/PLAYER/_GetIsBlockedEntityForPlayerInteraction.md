---
ns: PLAYER
aliases: ["_GET_HAS_PLAYER_DISCOVERED_CLAIMED_VEHICLE", "_GET_HAS_PLAYER_TAGGED_VEHICLE"]
confidence: rage.tools r1-medium
---
## _GET_IS_BLOCKED_ENTITY_FOR_PLAYER_INTERACTION

```c
// 0xD77E69A98E3441C5
BOOL _GET_IS_BLOCKED_ENTITY_FOR_PLAYER_INTERACTION(Player player, Vehicle p1);
```

## Parameters
* **player**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FF800",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Tests entity in list +0xBC/+0xC0 of player comp +0x10E8, the list _SET_BLOCK_ENTITY_FOR_PLAYER_INTERACTION (0xB755) fills; script gates 0xB755 on it. Fixes sort: HasPlayerDiscovered*<x<IsBlockedEntityForPlayerTargeting. Was TAGGED_VEHICLE."
}
```
