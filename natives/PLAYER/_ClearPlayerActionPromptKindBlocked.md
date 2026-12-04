---
ns: PLAYER
aliases: ["_CLEAR_PLAYER_ACTION_SYSTEM_FLAG", "_CLEAR_PLAYER_INTERACTION_SCRIPT_FLAG"]
confidence: rage.tools r1-medium
---
## _CLEAR_PLAYER_ACTION_PROMPT_KIND_BLOCKED

```c
// 0xFD4934121AAD0D2C
void _CLEAR_PLAYER_ACTION_PROMPT_KIND_BLOCKED(int flagIndex);
```

## Parameters
* **flagIndex**:

## Research
```json
{
 "rva": "0x044FD400",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Clears bit (i&31) of word i>>5 of library bitset +0x1ADC, the bit _SET_PLAYER_ACTION_PROMPT_KIND_BLOCKED (0x35C0) sets; twin noun. Sorts KeyCount<x<LabelText in the mirrored clear run. Was _CLEAR_PLAYER_INTERACTION_SCRIPT_FLAG."
}
```
