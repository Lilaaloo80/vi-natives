---
ns: PLAYER
aliases: ["_RESET_PED_TRACKED_BY_PLAYER"]
confidence: rage.tools exe-ghidra-medium
---
## _RESET_PED_UI_PROMPTS_FOR_PLAYER

```c
// 0xA99AE56F6F8C13AB
void _RESET_PED_UI_PROMPTS_FOR_PLAYER(int player, Ped p1);
```

## Parameters
* **player**:
* **p1**:

## Research
```json
{
 "rva": "0x04505A10",
 "calls": 19,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(player, ped): player-info +0x1098 per-ped map, removes the ped's entry and frees it with FUN_142239f20 (shared with _MODIFY_PLAYER_UI_PROMPT); scripts call it with GET_PLAYER_INDEX beside _MODIFY_PLAYER_UI_PROMPT_FOR_PED"
}
```
