---
ns: HUD
aliases: ["_POST_UI_MESSAGE_00"]
confidence: rage.tools iter2-medium
---
## _PLAY_HUD_MESSAGE_00

```c
// 0xC3D88B09FDB62E69
int _PLAY_HUD_MESSAGE_00(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C1670",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts a type-0 request on the UI message manager queue +0x1418, returns request id. 0xd8-byte message, style 0xB603BEDA from a scriptbase wrapper. Type number kept."
}
```
