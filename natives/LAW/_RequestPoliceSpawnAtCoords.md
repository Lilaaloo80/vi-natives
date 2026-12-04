---
ns: LAW
confidence: rage.tools iter2-medium
---
## _REQUEST_POLICE_SPAWN_AT_COORDS

```c
// 0x40EE23F48CCDCC65
BOOL _REQUEST_POLICE_SPAWN_AT_COORDS(Vector3 p0, Vector3 p1, Hash p2, Ped p3, int p4, BOOL p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Return value

## Research
```json
{
 "rva": "0x03E8F7F0",
 "calls": 10,
 "arg_cells": 9,
 "return_cells": 1,
 "evidence": "Ped's law incident via the lookup REPORT_POLICE_SPOTTED_PLAYER uses (pool 0x14a02ceb8), then law manager 0x14a9515f0 places a response at pos/normalised dir; heists pass _TAG_GET_TRANSFORM output and player ped, retry until true."
}
```
