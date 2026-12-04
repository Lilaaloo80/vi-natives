---
ns: VEHICLE
aliases: ["GET_VEHICLE_MAKE_NAME_HASH_FROM_MODEL"]
confidence: rage.tools iter1-medium
---
## _GET_VEHICLE_MARKET_CATEGORY_FROM_MODEL

```c
// 0x7279FD16F3057A70
Hash _GET_VEHICLE_MARKET_CATEGORY_FROM_MODEL(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A86AC0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x04A86AC0 (impl 0x04aab050): binary/linear search of DAT_14a922f30 by 64-bit modelHash returns info +0x18 Hash (1/1 cells); sibling of 0x8EA42ED7 (+0x1c, 5 localized labels) & 0xE88BDD93 (+0x14, year); sorts between MAKE_* and MOD_* in GET_VEHICLE_LAYOUT_HASH..NUMBER_OF_SEATS."
}
```
