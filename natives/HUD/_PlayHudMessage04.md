---
ns: HUD
aliases: ["_POST_UI_MESSAGE_04"]
confidence: rage.tools iter2-medium
---
## _PLAY_HUD_MESSAGE_04

```c
// 0x808D0C83BECE7ACE
int _PLAY_HUD_MESSAGE_04(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C1970",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts a type-4 request on the UI message manager queue +0x1418, returns request id. 0x68-byte message; style 0xEDE11BCF, ms/1000 duration, after _SET_CUSTOM_MESSAGE_STYLE. Type number kept."
}
```
