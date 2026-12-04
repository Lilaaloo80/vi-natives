---
ns: MISC
aliases: ["GET_MAP_ZONE_TYPE"]
confidence: rage.tools estimate low
---
## _GET_MANAGED_INSTANCE_HASH

```c
// 0xC4A38EA3C3ACF553
Hash _GET_MANAGED_INSTANCE_HASH(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A84030",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: validates the handle in instance pool 14a922ec8 (pool of _GET_INSTANCE_ITEM_*/_SET_INSTANCE_*) and returns record int +0x48, else 0; gamemodes falls back to another field when 0. Window GET_MAKE_NAME..< x <GET_MAX_AMMO.. forbids _GET_INSTANCE_*."
}
```
