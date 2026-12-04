---
ns: UIAPPS
aliases: ["_UNREGISTER_UIAPP_CALLBACKS", "_UNREGISTER_UIAPP_HANDLERS"]
confidence: rage.tools estimate low
---
## _UNREGISTER_PAGE_HANDLERS

```c
// 0x373CB2F4F4390173
void _UNREGISTER_PAGE_HANDLERS(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CE560",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: same erase of appHash from table 0x149e249a8 as _UNREGISTER_PAGE_CALLBACK without delegate; called before re-registering with _REGISTER_PAGE_CALLBACK and with Hash(arcade_game) on cleanup; must sort after it"
}
```
