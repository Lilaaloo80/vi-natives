---
ns: LAW
aliases: ["_SET_DISPATCH_BLOCKED_FOR_INCIDENT"]
confidence: rage.tools iter2-medium
---
## _SET_CRIME_INCIDENT_DISPATCH_FLAGS

```c
// 0xC728BBA9810D5D01
void _SET_CRIME_INCIDENT_DISPATCH_FLAGS(int p0, int p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x03E90380",
 "calls": 39,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Resolves incident; unless force returns when vfunc +0x88 is true; ORs or clears the byte mask at +0x114 of incident sub-object +0x2ab8. billionaireconfront passes (incident,8,1,0) and (incident,16,1,0). Sorts after ..._DISPATCH_DELAY."
}
```
