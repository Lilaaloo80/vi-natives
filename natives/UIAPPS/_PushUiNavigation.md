---
ns: UIAPPS
aliases: ["DATABINDING_HAS_ENTITY", "_DATABINDING_IS_DATA_PENDING"]
confidence: rage.tools iter1-medium
---
## _PUSH_UI_NAVIGATION

```c
// 0xFA1DBFBD03C82A74
BOOL _PUSH_UI_NAVIGATION(Any p0, Any p1, Any p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044CCD60",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "1444d0f90 wraps 3-cell UI path (142318f60) and runs 142319000 on UI router 0x149e249a0 returning status<2; scripts pass {progress,collectables_card,...} discarding return (shared.story000.cs:11277, gamemodes.cs:339156). Sync twin of 0x60C8."
}
```
