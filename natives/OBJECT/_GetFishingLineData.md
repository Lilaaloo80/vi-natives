---
ns: OBJECT
confidence: rage.tools estimate low
---
## _GET_FISHING_LINE_DATA

```c
// 0xE0F77EF5F108143D
BOOL _GET_FISHING_LINE_DATA(Entity p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A830F0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: rod object or ped's held weapon (144ab2530), fishing-rod extension 0xF8C4FCF4 (as _SET_FISHING_ROD_*), 142553d20 fills a 3-float struct; story000 compares f_0 with f_4 - 0.1. Must sort before _GET_FISHING_REEL_INPUT"
}
```
