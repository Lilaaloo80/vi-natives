---
ns: PLAYER
aliases: ["_CLOSE_PLAYER_GROUP", "_COMMIT_INTERACTION_GROUP_CHOICES"]
confidence: rage.tools r1-medium
---
## _CLEAR_PLAYER_ACTION_POINT_CHARACTER_VOICE

```c
// 0x6AF9F7BD3763C8DE
void _CLEAR_PLAYER_ACTION_POINT_CHARACTER_VOICE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD310",
 "calls": 49,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Queues clear of class 0xBC9641FE on group queue +0x7430; disasm: vtable 146625c90 used by _SET_PLAYER_ACTION_POINT_CHARACTER_VOICE tests id 0xBC9641FE. Sorts PointAppearance<x<PointDialogueContext. Was _COMMIT_INTERACTION_GROUP_CHOICES."
}
```
