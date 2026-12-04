---
ns: HUD
aliases: ["_UNHOOK_UI_EVENT_CALLBACK"]
confidence: rage.tools iter2-medium
---
## _UNHOOK_UI_MESSAGE_CALLBACK

```c
// 0x73B63EE760593425
void _UNHOOK_UI_MESSAGE_CALLBACK(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CB6A0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Types 4/12 only: finds the calling thread (+0x348) in the UI manager's callback map and zeroes it; gamemodes calls it with 12 when clearing the flag set right after _REGISTER_UI_MESSAGE_CALLBACK(12,..). UNREGISTER is out of window (UncuffPed<x<Unload)."
}
```
