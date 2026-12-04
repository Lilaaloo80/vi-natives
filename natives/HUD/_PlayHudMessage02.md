---
ns: HUD
aliases: ["_POST_UI_MESSAGE_02"]
confidence: rage.tools iter2-medium
---
## _PLAY_HUD_MESSAGE_02

```c
// 0x9E6D7DBA958A3325
int _PLAY_HUD_MESSAGE_02(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C17F0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts a type-2 request on the UI message manager queue +0x1418, returns request id. 0x68-byte message via FUN_141cf06d0(2,..); style 0x6D399D16, one localized text, 4 s. Type number kept."
}
```
