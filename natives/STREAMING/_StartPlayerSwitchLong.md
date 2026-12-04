---
ns: STREAMING
aliases: ["_START_PLAYER_TRANSITION_TO_PERSCHAR", "_START_PLAYER_SWITCH_TO_POSITION"]
confidence: rage.tools iter1-medium
---
## _START_PLAYER_SWITCH_LONG

```c
// 0x4FE0642E29F94E2F
void _START_PLAYER_SWITCH_LONG(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04462F30",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04462F30->0x0447dfa0->0x14265b230 takes 1-cell struct {fromPos,toPos,models,heading,bytes,flags,type}, rejects type==3, sets switch type 1 (LONG) with flags|0x100 and wraps heading to [-pi,pi]. gamemodes.story000 follows with SET_PLAYER_SWITCH_OUTRO; sorts after Multi."
}
```
