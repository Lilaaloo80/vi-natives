---
ns: VEHICLE
aliases: ["_IS_PLAYER_NEAR_TRAIN_RIDE", "_IS_PLAYER_NEAR_LINKED_VEHICLE"]
confidence: rage.tools iter2-medium
---
## _IS_PLAYER_NEAR_BOARDABLE_METRO_TRAIN

```c
// 0x29F5E41241BF2B67
BOOL _IS_PLAYER_NEAR_BOARDABLE_METRO_TRAIN();
```

## Return value

## Research
```json
{
 "rva": "0x04A97B60",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "current metromule_innercityloop route record (0x9060820D): its train (type 12..14) within 5 m of the player, at the player's stop, door/state ok and speed < 1 m/s -> true; discoverables ORs it with 0x9816 == 6/7"
}
```
