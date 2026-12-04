---
ns: LAW
confidence: rage.tools estimate low
---
## _SET_WANTED_ALERTED

```c
// 0xFF6F18C5F9E9CDA0
void _SET_WANTED_ALERTED(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E91A50",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: on a type-1 wanted incident sets bit 1 of +0xb246 (one-shot); scripts pass _GET_WANTED_INCIDENT_FOR_PED(ped,0,0) with SET_DISPATCH_COPS_FOR_PLAYER. Sorts _SET_WANTED_ACTION_INHIBITED_BY_SCRIPT < x < _SET_WANTED_AREA_RADIUS."
}
```
