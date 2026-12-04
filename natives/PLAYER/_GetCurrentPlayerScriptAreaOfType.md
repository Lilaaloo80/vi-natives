---
ns: PLAYER
confidence: rage.tools iter2-medium
---
## _GET_CURRENT_PLAYER_SCRIPT_AREA_OF_TYPE

```c
// 0x4C4D76F1366EEE3A
BOOL _GET_CURRENT_PLAYER_SCRIPT_AREA_OF_TYPE(Any* p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FF020",
 "calls": 20,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "type<10: local player component +0x13FC[type] script area id, area (144f1f810) with extension 0x91 -> fills {id,name hash,0,type} like _READ_NEAREST_SCRIPT_AREA_OF_TYPE; clubs compare f_4 to region_vice_*_name. Sits _GET_CURRENT_PLAYER_ID<x<_GET_DRIVE_*."
}
```
