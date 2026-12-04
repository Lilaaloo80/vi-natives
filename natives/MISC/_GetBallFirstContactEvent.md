---
ns: MISC
aliases: ["_GET_BALL_FIRST_HIT_IN_POOL_SHOT"]
confidence: rage.tools iter1-high
---
## _GET_BALL_FIRST_CONTACT_EVENT

```c
// 0x06453B8AE7AE3E39
int _GET_BALL_FIRST_CONTACT_EVENT(int p0, int p1, Vector3* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E84D40",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x03E84D40->0x143eb3080 scans pool ball record (stride 0xbb90) for first event with contact+0x1340!=-1, writes table-matrix-transformed world pos to outPosition, returns event index or -1; 0x9EDAAB12.cs:80345 passes index to _GET_NUMBER_OF_CUSHIONS_HIT_BEFORE_BALL_CONTACT"
}
```
