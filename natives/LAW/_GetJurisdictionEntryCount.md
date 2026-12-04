---
ns: LAW
aliases: ["_GET_JURISDICTION_NUM_POINTS_OF_TYPE"]
confidence: rage.tools iter2-medium
---
## _GET_JURISDICTION_ENTRY_COUNT

```c
// 0x0679B1B4C9972BAE
int _GET_JURISDICTION_ENTRY_COUNT(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E86120",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(area, type<3): script area ext 0x67 entry list +0x60 stride 0x18 matched by type, returns count +0xc; scripts loop i<count calling _GET_JURISDICTION_ENTRY(area,0,i). Sorts before it (longer form first)."
}
```
