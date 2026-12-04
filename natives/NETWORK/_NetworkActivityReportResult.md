---
ns: NETWORK
confidence: rage.tools estimate low
---
## _NETWORK_ACTIVITY_REPORT_RESULT

```c
// 0x58BECE7D02A750A7
void _NETWORK_ACTIVITY_REPORT_RESULT(Hash p0, int p1, BOOL p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04C14700",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: 4/0 cells; looks the hash up in the activity table 0x14aae3810 shared only with _NETWORK_ACTIVITY_SET_CURRENT and logs on a miss (body stripped). story000 passes (0x4EF9B888,-1,1,-1) at the bil finale. Sorts before SET_CURRENT."
}
```
