---
ns: HUD
aliases: ["_0x88FE6F8BBBDA6E46", "_REMOVE_LIST_ENTRY"]
confidence: rage.tools estimate low
---
## _REMOVE_LIST_MENU_ITEM

```c
// 0x88FE6F8BBBDA6E46
void _REMOVE_LIST_MENU_ITEM(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C2120",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: queues 0x10 cmd (vtable 146197e70) holding the index on the list-menu queue; shared Method_11 checks index < count, calls it, then count--; armoredcarrobbery removes a taken loot entry."
}
```
