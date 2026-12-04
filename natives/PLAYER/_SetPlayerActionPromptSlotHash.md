---
ns: PLAYER
aliases: ["_SET_PLAYER_ACTION_PROMPT_STYLE"]
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_PROMPT_SLOT_HASH

```c
// 0x948B0AEE2B0AB789
void _SET_PLAYER_ACTION_PROMPT_SLOT_HASH(int p0, int p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04507AC0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: appends {int,hash} to the action's array +0x960 (count +0x968) and re-sorts it by key; one call (4,0x4310E805) before 0x1523. Was PROMPT_STYLE, which does not fit an indexed list; window SCALE..TARGET_AT_COORDS."
}
```
