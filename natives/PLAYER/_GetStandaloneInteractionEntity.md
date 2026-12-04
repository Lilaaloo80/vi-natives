---
ns: PLAYER
aliases: ["_GET_STANDALONE_ACTION_ENTITY"]
confidence: rage.tools estimate low
---
## _GET_STANDALONE_INTERACTION_ENTITY

```c
// 0x5C2CB31B3FF34ADB
Entity _GET_STANDALONE_INTERACTION_ENTITY();
```

## Return value

## Research
```json
{
 "rva": "0x04501E10",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 2,
 "evidence": "LOW: () resolves the handle at player-action library 0x14A9B3E18 +0x1BC4 in the entity pool and returns a script ref (2 cells); gamemodes tests DOES_ENTITY_EXIST. Sorts _GET_SPOT_LIGHT_OUTER_ANGLE < x < _GET_STANDARD_NAME_HASH.."
}
```
