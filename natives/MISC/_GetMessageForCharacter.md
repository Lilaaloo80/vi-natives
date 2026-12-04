---
ns: MISC
aliases: ["_GET_ITEM_VARIANT_FOR_CHARACTER"]
confidence: rage.tools iter2-medium
---
## _GET_MESSAGE_FOR_CHARACTER

```c
// 0xB33E8AB4585E4033
int _GET_MESSAGE_FOR_CHARACTER(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03CD30F0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "type 1/2/3 dispatches to the cores of GET_PACKED_STAT_BOOL_CODE/INT_CODE/0x2942 (0x1492dfb80 indexes), -1 otherwise; gamemodes loops type 1..3 and feeds a non -1 result to _GET_TEXT_MESSAGE_DATA. Window GET_FINAL_RENDERED_CAM_ROT..IS_CAM_ACTIVE."
}
```
