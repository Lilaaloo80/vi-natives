---
ns: PED
aliases: ["_SET_NPC_TUNING_PRESET", "_SET_MISSION_CONTEXT"]
confidence: rage.tools iter2-medium
---
## _SET_MISSION_TUNING_PRESET

```c
// 0xB51AA43C1C6F19CA
void _SET_MISSION_TUNING_PRESET(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD74E0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Binary-searches the sorted 0x88-byte table 0x14a9e8a30 by hash and makes it current (0x146dd5860); _RESET_TUNING_PRESET restores the default. Shares callees with SET_PLAYER_HEALTH_RECHARGE_MULTIPLIER; activity scripts pass a hash."
}
```
