---
ns: PLAYER
aliases: ["_RESET_PLAYER_ACTION_PROGRESS", "_RESET_INTERACTION_PROGRESS"]
confidence: rage.tools iter2-high
---
## _CLEAR_PLAYER_ACTION_PROMPT_LABEL_TEXT

```c
// 0x9D88EF5E0845B08C
void _CLEAR_PLAYER_ACTION_PROMPT_LABEL_TEXT(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD450",
 "calls": 31,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Queues a clear (flag 1) of command class 0xAC4E72FE, the class _SET_PLAYER_ACTION_PROMPT_LABEL_TEXT queues (vtable 146625a50). Clear run mirrors the setter run; LabelText sorts before Label as in the setters."
}
```
