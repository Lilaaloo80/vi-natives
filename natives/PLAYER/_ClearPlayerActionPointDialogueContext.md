---
ns: PLAYER
aliases: ["_COMMIT_PLAYER_GROUP", "_COMMIT_INTERACTION_GROUP"]
confidence: rage.tools r1-medium
---
## _CLEAR_PLAYER_ACTION_POINT_DIALOGUE_CONTEXT

```c
// 0xD918A29DFF970F1C
void _CLEAR_PLAYER_ACTION_POINT_DIALOGUE_CONTEXT(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD360",
 "calls": 45,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Queues clear of class 0xBF8732D7 on group queue +0x7430; disasm: vtable 146625cf0 used by _SET_PLAYER_ACTION_POINT_DIALOGUE_CONTEXT tests id 0xBF8732D7. Sorts PointCharacterVoice<x<PromptKeyCount. Was _COMMIT_INTERACTION_GROUP."
}
```
