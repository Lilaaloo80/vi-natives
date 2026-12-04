---
ns: VEHICLE
aliases: ["GET_VEHICLE_ITEM_HAS_TAG"]
confidence: rage.tools iter2-medium
---
## _GET_VEHICLE_MAKE_TEXT_INFO_FROM_MODEL

```c
// 0x71BAF6DA5F71A88F
BOOL _GET_VEHICLE_MAKE_TEXT_INFO_FROM_MODEL(Hash p0, Any* p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A869B0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Model table 14a922f30 +0xb4 make key -> make table 14a922f38 (shared with _GET_VEHICLE_MAKE_TEXT/LOGO_FROM_MODEL): writes record +0x10 text and +0x18 hash, true when found. Narrow window MakeTextFromModel<x<MakeTexture."
}
```
