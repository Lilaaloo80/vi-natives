---
ns: PLAYER
aliases: ["_REENABLE_PLAYER_ACTIONS"]
confidence: rage.tools iter2-medium
---
## _REENABLE_PLAYER_ACTION_CATEGORIES

```c
// 0xB448D91A495F1B5F
void _REENABLE_PLAYER_ACTION_CATEGORIES();
```

## Research
```json
{
 "rva": "0x04504900",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Zeroes byte 0x149e24f51, the mask _DISABLE_PLAYER_ACTION_CATEGORIES ORs bits into (its clear twin); clubdeal calls it in cleanup after _CLEAR_PLAYER_INTERACTIVE_FOCUS. Between _READ_NEAREST_SCRIPT_AREA_OF_TYPE and _REFRESH_SCRIPT_AREA_STATE."
}
```
