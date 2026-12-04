---
ns: LAW
aliases: ["_GET_LAST_KNOWN_HIDING_COORDS_FOR_PED", "_GET_LAW_LAST_KNOWN_COORDS"]
confidence: rage.tools estimate low
---
## _GET_LAW_PED_THAT_LAST_SAW_PED

```c
// 0xF956E9F9C834CCDA
Ped _GET_LAW_PED_THAT_LAST_SAW_PED(Ped p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E864E0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 2,
 "evidence": "LOW: law record of (ped,int,bool) (helper shared with _GET_TIME_SINCE_LAST_SEEN_BY_LAW, +0xacc0) gives a ped-pool index at +0xac24, returned as a 2-cell handle (guid made if absent); not coords. clubgetevidence reacts when it changes in a chase."
}
```
