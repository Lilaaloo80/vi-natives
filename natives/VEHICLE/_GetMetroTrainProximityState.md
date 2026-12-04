---
ns: VEHICLE
aliases: ["_GET_PLAYER_TRAIN_RIDE_STATE", "_GET_PLAYER_LINKED_VEHICLE_STATE"]
confidence: rage.tools iter2-medium
---
## _GET_METRO_TRAIN_PROXIMITY_STATE

```c
// 0x9816D9FFE7914407
int _GET_METRO_TRAIN_PROXIMITY_STATE();
```

## Return value

## Research
```json
{
 "rva": "0x04A97B10",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "walks perschar 0x9060820D (decodes to .../train_routes/metromule_innercityloop) trains (type 12..14) at the player's stops; bands 16/6/2 m and moving/stopped -> 1..4, +4 for the first; discoverables hides prompts on 6/7"
}
```
