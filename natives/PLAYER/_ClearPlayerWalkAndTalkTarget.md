---
ns: PLAYER
aliases: ["_CLEAR_PLAYER_INTERACTIVE_FOCUS_TARGET", "_CLEAR_PLAYER_VIEW_FOCUS_ENTITY"]
confidence: rage.tools r1-medium
---
## _CLEAR_PLAYER_WALK_AND_TALK_TARGET

```c
// 0x7AB3709D6F72B48D
void _CLEAR_PLAYER_WALK_AND_TALK_TARGET(int player);
```

## Parameters
* **player**:

## Research
```json
{
 "rva": "0x044FD6D0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Resets player comp +0x10C0 (ref +0x700 released, +0x720=-1, +0x734=0), the component 0xAE02 _SET_PLAYER_WALK_AND_TALK_TARGET retargets and _SET_WALK_AND_TALK_STYLE writes; twin noun. Last of subblock after CharacterStateRequest. Was VIEW_FOCUS_ENTITY."
}
```
