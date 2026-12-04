---
ns: MAP
aliases: ["IS_ANY_SCRIPTED_TASK_ACTIVE", "_HAS_GAME_STATE_READY"]
confidence: rage.tools iter1-medium
---
## _IS_MINIMAP_READY

```c
// 0xFC24FC11F934CD75
BOOL _IS_MINIMAP_READY();
```

## Return value

## Research
```json
{
 "rva": "0x044C02B0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x044C02B0->0x020f4590: calls MAP/HUD init 144ec8b40 and checks *(int*)(0x1474f8ac8+0x10)==4 (0x60B before MAP::_SET_BLIP_TYPE_ENABLED 0x1474f8b28); story000 state machine gates on it. Not IS_LOADING_SCREEN_VISIBLE. Renamed from _HAS_* to IS_* to fit window."
}
```
