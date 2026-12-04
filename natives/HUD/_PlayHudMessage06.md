---
ns: HUD
aliases: ["QUERY_HANDLE_TYPE"]
confidence: rage.tools iter2-medium
---
## _PLAY_HUD_MESSAGE_06

```c
// 0x8087DCA1216118D5
int _PLAY_HUD_MESSAGE_06(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C1A30",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Posts a type-6 request on the UI message manager queue +0x1418, returns request id. 0x70-byte message; style 0xD280BCEC, a float and two handles. Type number kept."
}
```
