---
ns: UIAPPS
aliases: ["_UNREGISTER_UIAPP_CALLBACK"]
confidence: rage.tools iter2-medium
---
## _UNREGISTER_PAGE_CALLBACK

```c
// 0xEA985A67AAF84F7A
void _UNREGISTER_PAGE_CALLBACK(Hash p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CE510",
 "calls": 66,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Erases appHash entry from callback table 0x149e249a8 filled by _REGISTER_PAGE_CALLBACK(hash, delegate); same signature, delegate unused; cleanup with Hash(credits)/(photomode); sorts after UnregisterObject"
}
```
