---
ns: HUD
aliases: ["POOL_INDEX_FROM_HANDLE"]
confidence: rage.tools iter2-medium
---
## _PLAY_HUD_MESSAGE_03

```c
// 0x4D217EB6E757EA26
int _PLAY_HUD_MESSAGE_03(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C18B0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts a type-3 request on the UI message manager queue +0x1418, returns request id. 0x80-byte message; scriptbase wrappers fill float, byte and handle fields. Type number kept."
}
```
