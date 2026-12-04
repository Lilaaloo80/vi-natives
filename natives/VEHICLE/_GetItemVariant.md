---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _GET_ITEM_VARIANT

```c
// 0x3B68CCEB6494CEB8
Hash _GET_ITEM_VARIANT(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83D10",
 "calls": 60,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: vehicle item table 14a922f20 record+0x10 -> +0x14 (between name +0xc and model +0x18), -1 if absent; scripts pass _GET_CURRENT_VEHICLE_ITEM and use the result as a key for attribute lookups. Noun guessed; window GetItemParentKey<x<GetLanding."
}
```
