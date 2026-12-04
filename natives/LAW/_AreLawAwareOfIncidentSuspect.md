---
ns: LAW
aliases: ["_ARE_INCIDENT_WITNESSES_ACTIVE"]
confidence: rage.tools estimate low
---
## _ARE_LAW_AWARE_OF_INCIDENT_SUSPECT

```c
// 0x6FD10A05F266475D
BOOL _ARE_LAW_AWARE_OF_INCIDENT_SUSPECT(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E82B70",
 "calls": 22,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: finds incident by id (141397390), needs state 1, then the lost-track test shared with _HAS_LAW_LOST_TRACK_OF_PED (recent sighting, radius, law peds aware); scripts start a 20 s clear-wanted timer when false; sorts before ARE_WITNESSES_ACTIVE"
}
```
