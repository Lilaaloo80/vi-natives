---
ns: PLAYER
aliases: ["_0xE395CAB147DE2867", "_COMPLETE_INTERACTION"]
confidence: rage.tools r1-medium
---
## _CLEAR_PLAYER_ACTION_PROMPT_KEY_COUNT

```c
// 0xE395CAB147DE2867
void _CLEAR_PLAYER_ACTION_PROMPT_KEY_COUNT(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD3B0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Exact inverse of _SET_PLAYER_ACTION_PROMPT_KEY_COUNT: sets option 0xFECD3795 to 1 (setter writes 0) and clears class 0x8A06BD20 (vtable 146625c30, disasm) on queue +0x6F90. Sorts PointDialogueContext<x<KindBlocked. Was _SET_..._MOTION_TRIGGER."
}
```
