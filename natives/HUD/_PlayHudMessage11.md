---
ns: HUD
aliases: ["_POST_UI_MESSAGE_11"]
confidence: rage.tools iter2-medium
---
## _PLAY_HUD_MESSAGE_11

```c
// 0xBA7724030088670D
int _PLAY_HUD_MESSAGE_11(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C1C70",
 "calls": 44,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts a type-11 request on the UI message manager queue +0x1418, returns request id. 0x68-byte message via FUN_141cf06d0(0xB,..); style 0xBC0DEBB4, text, 4 s; 44 calls. Type number kept."
}
```
