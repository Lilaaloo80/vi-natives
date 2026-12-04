---
ns: ITEMDATABASE
aliases: ["_GET_INVENTORY_ITEM_KEY"]
confidence: rage.tools estimate low
---
## _GET_INSTANCE_ITEM_DATABASE_KEY

```c
// 0xD5EB6B16E95E5493
Hash _GET_INSTANCE_ITEM_DATABASE_KEY(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A834F0",
 "calls": 19,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: same instance pool 14a922ec8, returns the u32 at record +0x18 (0 when stale); gamemodes compares it to fixed hashes (0x303B6E25...) and looks it up in item sets; _GET_INSTANCE_ITEM_HASH reads +4. Sorts _GET_INSTANCE_GUID < x < _GET_INSTANCE_ITEM_HAS_*."
}
```
