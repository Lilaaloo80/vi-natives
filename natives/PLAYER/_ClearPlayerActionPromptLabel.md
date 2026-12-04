---
ns: PLAYER
aliases: ["_RESET_PLAYER_ACTION_STATE", "_CLEAR_INTERACTION_STATE"]
confidence: rage.tools iter2-high
---
## _CLEAR_PLAYER_ACTION_PROMPT_LABEL

```c
// 0xBF64780B15DB456B
void _CLEAR_PLAYER_ACTION_PROMPT_LABEL(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD4A0",
 "calls": 55,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Queues a clear (flag 1) of command class 0xE87CE88B, the class _SET_PLAYER_ACTION_PROMPT_LABEL queues (vtable 146625a20). Scripts clear both before setting a new label; sorts after the LabelText twin, before _CLEAR_PLAYER_ACTION_TARGET_*."
}
```
