---
ns: LAW
confidence: rage.tools estimate low
---
## _SET_MISSION_DISPATCH_ENABLED

```c
// 0xD7E57470B7F6F964
void _SET_MISSION_DISPATCH_ENABLED(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E90C70",
 "calls": 26,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: on a type-1 incident sets bit 43 of flags +0xb240; policechopperhunt sets 1 after REPORT_CRIME with _SET_ALLOW_LAW_INCIDENT(i,0), clears it with allow 1; vehicleracing clears it. Window _SET_MESH_WETNESS_LOCKED..._SET_MISSION_ENTITY_*."
}
```
