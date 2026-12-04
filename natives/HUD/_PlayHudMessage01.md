---
ns: HUD
aliases: ["_POST_UI_MESSAGE_01"]
confidence: rage.tools iter2-medium
---
## _PLAY_HUD_MESSAGE_01

```c
// 0xE03ED5F3CF89BE78
int _PLAY_HUD_MESSAGE_01(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C1730",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts a type-1 request on the UI message manager queue +0x1418, returns request id. 0x70-byte message; style 0xCFDA72CC, two localized texts and a duration (race titles). Type number kept."
}
```
