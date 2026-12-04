---
ns: MISC
aliases: ["_GET_PROP_HASH_FROM_STRUCT", "_GET_PROPERTY_ALIAS_HASH"]
confidence: rage.tools estimate low
---
## _GET_PROPERTY_LABEL_HASH

```c
// 0xCFAA3941C99C273E
Hash _GET_PROPERTY_LABEL_HASH(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E86FE0",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: reads a hash through the pointer and maps ~10 fixed hashes to others (two keep 0xA7EF53B4, unknown -> 0). shared.cs feeds each item effect from _PLAYER_GET_ITEM_EFFECTS and passes the results to HUD::_CREATE_LOCALIZED_TEXT."
}
```
