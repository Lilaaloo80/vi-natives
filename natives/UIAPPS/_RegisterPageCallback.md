---
ns: UIAPPS
aliases: ["_REGISTER_UIAPP_CALLBACK", "_DATABINDING_REGISTER_SOURCE_CALLBACK"]
confidence: rage.tools iter1-high
---
## _REGISTER_PAGE_CALLBACK

```c
// 0x6798EC4CB000A1CB
void _REGISTER_PAGE_CALLBACK(Hash p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CCF90",
 "calls": 25,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "145beffc0 inserts (appHash,delegate) in UI-app/page callback table 0x149e249a8, paired with 0xEA98 (_UNREGISTER_UIAPP_CALLBACK) & 0x373C on same table; 25 calls pass photomode/credits/progress_menu/atm/shop_menu. Sorts RegisterObject..RegisterScript*."
}
```
