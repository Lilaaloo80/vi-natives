---
ns: PLAYER
aliases: ["_ARE_ANY_RECENT_PLAYER_TARGETS_DOWN", "_ARE_ANY_WITNESSES_TO_PLAYER"]
confidence: rage.tools iter2-medium
---
## _ARE_ANY_PEDS_SUSPICIOUS_OF_PLAYER

```c
// 0xCE3B788D5B3C6F40
BOOL _ARE_ANY_PEDS_SUSPICIOUS_OF_PLAYER(Player p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FC8B0",
 "calls": 8,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Local player component +0x10e0 target list (+0x20, count +0x28): true if an entry resolves to a valid ped with float +0x48 > 0, same list/float _GET_SUSPICION_LEVEL_OF_PED reads. story000 blocks chat on it. Sorts _ALTER_PLAYER_ACTION_* < x < _ARE_VEHICLE_*."
}
```
