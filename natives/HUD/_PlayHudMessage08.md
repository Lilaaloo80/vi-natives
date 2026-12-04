---
ns: HUD
aliases: ["_POST_UI_MESSAGE_08"]
confidence: rage.tools iter2-medium
---
## _PLAY_HUD_MESSAGE_08

```c
// 0x980649006A81A193
int _PLAY_HUD_MESSAGE_08(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C1BB0",
 "calls": 25,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts a type-8 request on the UI message manager queue +0x1418, returns request id. 0x88-byte message; basketball fills style 0x529FB58C with points 2/3. Type number kept."
}
```
