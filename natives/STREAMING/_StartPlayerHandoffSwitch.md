---
ns: STREAMING
aliases: ["START_PLAYER_SWITCH", "_START_PLAYER_SWITCH"]
confidence: rage.tools iter1-medium
---
## _START_PLAYER_HANDOFF_SWITCH

```c
// 0x418326E5C44A0CB2
void _START_PLAYER_HANDOFF_SWITCH(Any* switchParams);
```

## Parameters
* **switchParams**:

## Research
```json
{
 "rva": "0x04462E90",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04462E90->0x0447e070->0x14265bc40 takes 1-cell struct {fromPed,toPed,flags,type}, requires prefetched state 0x1476d4d68==1 (clearing it) and sets switch type 5 (0x1476d4a40). Differs from 4-arg GTA V START_PLAYER_SWITCH; gamemodes.story000 polls _GET_EXTENDED_SWITCH_STAGE."
}
```
