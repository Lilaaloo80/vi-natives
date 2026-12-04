---
ns: HUD
aliases: ["REQUEST_STREAMED_TEXTURE", "_HUD_QUEUE_TEXT_ENTRY_WITH_SUBTEXT"]
confidence: rage.tools estimate low
---
## _INSERT_LIST_MENU_ITEM_WITH_SUBTEXT

```c
// 0xD508CB8181F36F94
void _INSERT_LIST_MENU_ITEM_WITH_SUBTEXT(Any p0, Any p1, BOOL p2, BOOL p3, BOOL p4, int p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x044BFBC0",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: two-text twin of _INSERT_LIST_MENU_ITEM (same 0x20 cmd, second text filled); shared Method_10 (text,subtext,1,p3,1,-1) then count++; armoredcarrobbery adds loot entries. Sorts before its shorter twin."
}
```
