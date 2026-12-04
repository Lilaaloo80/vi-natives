---
ns: LAW
confidence: rage.tools estimate low
---
## _GET_IS_PED_SPOTTED_BY_LAW

```c
// 0xEF280E0ED5DFF234
BOOL _GET_IS_PED_SPOTTED_BY_LAW(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E85F00",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: (ped, jurisdiction from Hash(\"law\")): wanted component; true if global law flag +0xb26e bit2, else dispatch response for jurisdiction has a unit with flag 0x40. Scripts gate on _GET_WANTED_INCIDENT_FOR_PED!=-1 then _SET_MISSION_DISPATCH_ENABLED."
}
```
