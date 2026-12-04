---
ns: COLLECTABLE
aliases: ["_COLLECTABLE_GET_PICKUP_MODEL", "_COLLECTABLE_GET_REGION"]
confidence: rage.tools estimate low
---
## _COLLECTABLE_GET_PICKUP_ITEM

```c
// 0x102D596C28D54642
Hash _COLLECTABLE_GET_PICKUP_ITEM(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CCF280",
 "calls": 17,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: collectable definition +0x44 (-1 when missing). Scripts treat it as an ITEMDATABASE key: _ITEMDATABASE_IS_KEY_VALID on it, sell_shop_default price lookup, give-item call. PartFound < x < RewardForType."
}
```
