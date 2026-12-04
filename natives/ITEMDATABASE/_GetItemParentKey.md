---
ns: ITEMDATABASE
confidence: rage.tools estimate low
---
## _GET_ITEM_PARENT_KEY

```c
// 0xE3D22B2FE484F784
Hash _GET_ITEM_PARENT_KEY(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83CB0",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: sorted item table 14a922f18 (id +0x20), loaded -> def+0x10 -> +0xC, else -1; shared feeds the result to a sell_shop_default price lookup. Sorts between _GET_ITEM_CATEGORY and _GET_ITEM_VARIANT."
}
```
