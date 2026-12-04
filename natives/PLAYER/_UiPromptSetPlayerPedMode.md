---
ns: PLAYER
aliases: ["_SET_PLAYER_STANCE_STATE", "_UI_PROMPT_SET_PLAYER_INPUT_MODE"]
confidence: rage.tools iter1-medium
---
## _UI_PROMPT_SET_PLAYER_PED_MODE

```c
// 0xFBF3B1BC86379A34
void _UI_PROMPT_SET_PLAYER_PED_MODE(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0450BD20",
 "calls": 43,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x0450BD20->FUN_14450c3d0: local player ped comp 0x13 (FUN_14040c570), FUN_1439aa7f0 maps mode 0/1/2->0/5/3 to +0x35bd0, flag 0x2000, blackboard 0x2e5e37fd; 43 heist calls. C++ SetP* interleaved in UI_PROMPT_SET_* (like SET_DISABLE_BREAKING); prefix kept for LIS."
}
```
