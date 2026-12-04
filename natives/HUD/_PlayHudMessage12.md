---
ns: HUD
aliases: ["_POST_UI_MESSAGE_12"]
confidence: rage.tools iter2-medium
---
## _PLAY_HUD_MESSAGE_12

```c
// 0xDEC439A6D9502CAB
int _PLAY_HUD_MESSAGE_12(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C1D30",
 "calls": 12,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts a type-12 request on the UI message manager queue +0x1418, returns request id. 0xC8-byte message; discoverables/drone racing fill style 0xFDECCF42, text, duration. Type number kept."
}
```
