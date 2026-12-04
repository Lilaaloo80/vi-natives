---
ns: LAW
aliases: ["_SET_DISPATCH_ALWAYS_FOR_INCIDENT"]
confidence: rage.tools estimate low
---
## _SET_CRIME_INCIDENT_DISPATCH_ALWAYS

```c
// 0xC62EB7180D2D9B96
void _SET_CRIME_INCIDENT_DISPATCH_ALWAYS(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E902E0",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: on a type-1 incident sets bit 60 of flags +0xb240; heist scripts call (incident,1) beside _SET_INCIDENT_DISPATCH_ENABLED(i,0), _IMMEDIATELY_REPORT_INCIDENT and 0xD832. Sorts between ..._DISPATCH_ALLOWED and ..._DISPATCH_DELAY."
}
```
