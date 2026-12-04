---
ns: MISC
aliases: ["_SET_LOCATION_RESTRICTED_UNTIL"]
confidence: rage.tools estimate low
---
## _SET_LOCATION_POPULATION_RESTRICTED_UNTIL

```c
// 0x664FF060F67AC7ED
void _SET_LOCATION_POPULATION_RESTRICTED_UNTIL(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A90440",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: kind-1 twin of 0x2FD5 on the same timer map 147bd6130 (key location<<16|1<<8|byte from GUID record +0x68), checked by 0x4CA9; always called after 2FD5 with the same expiry. POPULATION is a guess."
}
```
