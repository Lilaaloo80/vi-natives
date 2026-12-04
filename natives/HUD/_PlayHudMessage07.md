---
ns: HUD
aliases: ["_POST_UI_MESSAGE_07"]
confidence: rage.tools iter2-medium
---
## _PLAY_HUD_MESSAGE_07

```c
// 0x5E66DD02E54CC35C
int _PLAY_HUD_MESSAGE_07(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C1AF0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts a type-7 request on the UI message manager queue +0x1418, returns request id. 0xF8-byte message; shared cancels the old id with SET_BLIP_PRIORITY(7,id) first. Type number kept."
}
```
