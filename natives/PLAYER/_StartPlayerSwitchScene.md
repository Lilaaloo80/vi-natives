---
ns: PLAYER
confidence: rage.tools iter1-medium
---
## _START_PLAYER_SWITCH_SCENE

```c
// 0x0C6D702E1CFE82CE
BOOL _START_PLAYER_SWITCH_SCENE(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x045092D0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x045092D0->FUN_14450f5e0: looks up 0xa8 scene entry in 0x14926a4b8 by struct hash f_14 or GUID f_4, requires area f_18/f_1C (_GET_SCRIPT_AREA_FROM_NAME_HASH), packs flags f_24..f_27, queues on 0x149e256f0, returns BOOL; switchscenes/storyhubs/introboatchase."
}
```
