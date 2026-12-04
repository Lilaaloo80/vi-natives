---
ns: SCRIPT
aliases: ["SET_GAME_MODE_PARAM"]
confidence: rage.tools iter2-medium
---
## _REGISTER_GLOBAL_SAVE_DATA

```c
// 0x23C6CA4EAF1F38F6
void _REGISTER_GLOBAL_SAVE_DATA(Any p0, Any p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x0450B160",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(delegate, delegate, typeof) -> 1417b67b0(d1,d2, fixed category 0x10, type, flag 1): the save-data registry of 0x1044/0x4EA8, global category that _RESET_GLOBAL_SAVE_DATA_REGISTRATIONS clears; gamemodes passes PhotoModePresetSaveData."
}
```
