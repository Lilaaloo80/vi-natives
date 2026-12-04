---
ns: STREAMING
aliases: ["_START_PLAYER_TELEPORT_SWITCH"]
confidence: rage.tools iter1-medium
---
## _START_PLAYER_MULTI_SWITCH

```c
// 0x0D8AD85198086247
void _START_PLAYER_MULTI_SWITCH(Any* switchParams);
```

## Parameters
* **switchParams**:

## Research
```json
{
 "rva": "0x04462EE0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04462EE0->0x0447e010->0x14265b740 takes 1-cell struct {fromPos,toPos,models,heading,isInside,flags}, rejects if switching/handoff active, sets switch type 4 (checked by IS_SWITCH_TO_MULTI_FIRSTPART_FINISHED). gamemodes.story000 polls IS_SWITCH_TO_MULTI_FIRSTPART_FINISHED."
}
```
