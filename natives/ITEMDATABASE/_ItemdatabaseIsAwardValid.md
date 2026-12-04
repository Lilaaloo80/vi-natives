---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_PRIORITY_ACCESS_AWARD"]
confidence: rage.tools r1-high
---
## _ITEMDATABASE_IS_AWARD_VALID

```c
// 0xB3F7481910DAB0E5
BOOL _ITEMDATABASE_IS_AWARD_VALID(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E8DE50",
 "calls": 27,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Returns award-table lookup (140312600 on 14abb81f8) != 0, no flag read; scripts pass (award,0) as an existence check before claiming. RDR2 community GET_PRIORITY_ACCESS_AWARD breaks IsAwardDisabled < x < IsBundleValid; this fits. [RDR2 same native: _ITEMDATABASE_GET_PRIORITY_ACCESS_AWARD] [RDR2 same native: _ITEMDATABA"
}
```
