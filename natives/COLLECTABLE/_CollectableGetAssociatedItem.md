---
ns: COLLECTABLE
aliases: ["_COLLECTABLE_GET_ASSOCIATED_HASH"]
confidence: rage.tools iter2-medium
---
## _COLLECTABLE_GET_ASSOCIATED_ITEM

```c
// 0x091F78A6E0F81670
Hash _COLLECTABLE_GET_ASSOCIATED_ITEM(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CCECE0",
 "calls": 8,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Resolves the collectable definition (helper of _COLLECTABLE_GET_CATEGORY) and returns hash +0x48; scripts feed it to _ITEMDATABASE_GET_PRIORITY_ACCESS_AWARD and inventory add, and tag the spawned prop. Between _CATEGORY_HAS_ITEM and _GET_CATEGORY_NAME"
}
```
