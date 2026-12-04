---
ns: PLAYER
aliases: ["_RESET_PLAYER_CAMERA_OVERRIDE", "_RESET_PLAYER_FORCE_SPECIAL_ABILITY"]
confidence: rage.tools estimate low
---
## _RESET_PLAYER_BEHAVIOUR_OVERRIDE_FLAGS

```c
// 0xEB7F0F5F5731E5B8
void _RESET_PLAYER_BEHAVIOUR_OVERRIDE_FLAGS();
```

## Research
```json
{
 "rva": "0x04505B70",
 "calls": 7,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: same record byte +4 = 0, wiping every mask 0x54A7 (_SET_PLAYER_BEHAVIOUR_OVERRIDE_FLAGS) sets; called at script-cam/vehicle teardown beside 0xCC6B. Sorts _RESET_PLAYER_AIM_OVERRIDE < x < _RESET_PLAYER_HEALTH_RECHARGE."
}
```
