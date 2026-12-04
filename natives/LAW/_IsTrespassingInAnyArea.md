---
ns: LAW
aliases: ["_IS_TRESPASSING"]
confidence: rage.tools estimate low
---
## _IS_TRESPASSING_IN_ANY_AREA

```c
// 0xC5A271146D698CDF
BOOL _IS_TRESPASSING_IN_ANY_AREA(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BD2410",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: law comp slot 0x10: for each kind in mask (1,2,4) scans all 0x1b0-byte area records (map +0x1e0/+0x1e8), takes min level (default 2); true when 0. By-id twin 0x36BEC246 sorts after it. Scripts pass 7 for player/perschar."
}
```
