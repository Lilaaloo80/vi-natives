---
ns: MISC
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_DISPLAY_INFO

```c
// 0x6C86541175C8A400
BOOL _TRY_GET_LOCATION_DISPLAY_INFO(int p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04509C50",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Map 0 of 149e24e78, then a per-state sub-map; copies 3 cells whose +8/+12 are name/description text labels (DOES_TEXT_LABEL_EXIST, _CREATE_LOCALIZED_TEXT). Scripts pass _GET_CONTENT_LOCATION_STATE, retry with 0."
}
```
