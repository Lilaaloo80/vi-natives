---
ns: MISC
confidence: rage.tools iter2-medium
---
## _ADD_FORCED_EVENT_AT_COORDS

```c
// 0xD66CDDD3B29DCF00
void _ADD_FORCED_EVENT_AT_COORDS(Hash p0, int p1, float p2, Vector3 p3, Hash p4, Hash p5, int p6, Hash p7, Hash p8, Hash p9);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:
* **p8**:
* **p9**:

## Research
```json
{
 "rva": "0x0445C500",
 "calls": 11,
 "arg_cells": 11,
 "return_cells": 0,
 "evidence": "Keyed by hash: map 14ab76ad0 entry gets now-hours*3600 and two tag hashes, a 0x50 record gets coords+ints and a {time,type} log entry, then re-queues map-state requests (14ab7eab0). Add twin of _CLEAR_FORCED_EVENT (0xD9EA); robbery scripts pass bank."
}
```
