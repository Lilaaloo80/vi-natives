---
ns: TASK
aliases: ["_IS_PED_HOLDING_INVENTORY_ITEM"]
confidence: rage.tools estimate low
---
## _IS_PED_ITEM_INTERACTION_INTERRUPTIBLE

```c
// 0xD0E93B68BF567D00
BOOL _IS_PED_ITEM_INTERACTION_INTERRUPTIBLE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C18180",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: player-type ped, item-interaction task 0x162 (144f3e9a0), 141789990 gate over its phone child 0x163, then phone state +0x290 in {9,10,30,31} or interaction flags 8/0x10 or +0x2b9 bit 3. shared.cs step conditions 6/7 test it on PLAYER_PED_ID."
}
```
