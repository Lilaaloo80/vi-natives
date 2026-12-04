---
ns: HUD
aliases: ["SET_BLIP_PRIORITY"]
confidence: rage.tools r1-medium
---
## _CLEAR_MESSAGE_REQUEST

```c
// 0x028F05B3DB4CB0FA
void _CLEAR_MESSAGE_REQUEST(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044BD300",
 "calls": 169,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Not a blip: 1444f7740 gets the UI message manager and posts command 2 {type,id} to its +0x1418 queue; shared cancels a _PLAY_HUD_MESSAGE_07 id with (7,id) before reposting. Demoted official; fits C++ run ClearLookAt..ClearPausemap."
}
```
