---
ns: HUD
aliases: ["_0x2C6E0E183E98C78F", "_SET_FEATURED_ENTRY_INDEX"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_LIST_MENU_HIGHLIGHT

```c
// 0x2C6E0E183E98C78F
void _SET_ENTITY_LIST_MENU_HIGHLIGHT(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C2FB0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: queues a 0x10 cmd (vtable 146197fb0) with an index on the list-menu queue; shared Method_14, called with 0 before opening and after a removal. Renamed for order: sits SetEntityInteractionPersona<x<SetEntityObjectInteractionFlag."
}
```
