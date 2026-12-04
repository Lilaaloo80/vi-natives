---
ns: PLAYER
aliases: ["_APPLY_RELATIONSHIP_EVENT", "_ADD_RELATIONSHIP_REACTION"]
confidence: rage.tools iter2-medium
---
## _ADD_STORY_CHARACTER_TEMPERAMENT_EVENT

```c
// 0x708516B9C4A33070
void _ADD_STORY_CHARACTER_TEMPERAMENT_EVENT(Player p0, Hash p1, Ped p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044FC1C0",
 "calls": 525,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "(player,hash,ped): player record -> FUN_1428493d0 applies configured event, sharing helpers 142848f80/fd0/9130 with _ADD_STORY_CHARACTER_TEMPERAMENT_DELTA; optional ped keyed map. Exec order DELTA < x < ADD_TO_PLAYER_ALT_LIST."
}
```
