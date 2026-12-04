---
ns: VEHICLE
aliases: ["_GET_RGB_FROM_PAINT_ITEM"]
confidence: rage.tools estimate low
---
## _GET_PURCHASABLE_PAINT_RGB

```c
// 0xCC9674C536710C5C
BOOL _GET_PURCHASABLE_PAINT_RGB(Hash p0, Any* p1, Any* p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04A858D0",
 "calls": 6,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: mod item table 0x14ab83eb8 entry -> colour item in 0x14a922f70 -> packed colour, bytes written as r,g,b; scripts read paint slots 0xFDB508CB/0x96853611 and compare colours (redmean). Window PROP_WORLD_POSITION<x<GET_RANDOM"
}
```
