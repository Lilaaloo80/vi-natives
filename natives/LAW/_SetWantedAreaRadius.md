---
ns: LAW
confidence: rage.tools estimate low
---
## _SET_WANTED_AREA_RADIUS

```c
// 0x058300C864B3A9B4
void _SET_WANTED_AREA_RADIUS(int p0, float p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03E91AA0",
 "calls": 27,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: unless force returns when incident vfunc +0x88 is true; on a type-1 incident stores the float at +0xacd8; scripts pass 2.0, 8.0, 1e7 and -1 (reset) beside SET_DISPATCH_COPS_FOR_PLAYER. Sorts _SET_WANTED_ALERTED < x < 0x21BD."
}
```
