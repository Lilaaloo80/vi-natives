---
ns: LAW
aliases: ["_GET_JURISDICTION_POINT_COORDS"]
confidence: rage.tools iter2-medium
---
## _GET_JURISDICTION_ENTRY

```c
// 0xFB7FCD582A0EF376
Vector3 _GET_JURISDICTION_ENTRY(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E86180",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "(area,type<3,index): script area ext 0x67 entry list matched by type, returns 16 bytes at +0x10+index*0x30, zero if out of range. Twin of _GET_JURISDICTION_ENTRY_COUNT (loop i<count); shared.cs keys Dictionary<Vector3,bool> with it."
}
```
