---
ns: LAW
aliases: ["_SET_DISPATCH_ALLOWED_FOR_INCIDENT"]
confidence: rage.tools estimate low
---
## _SET_CRIME_INCIDENT_DISPATCH_ALLOWED

```c
// 0x8A31B74018B9ED44
void _SET_CRIME_INCIDENT_DISPATCH_ALLOWED(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E90290",
 "calls": 28,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: on a type-1 incident (+0x2b58) sets bit 6 of +0xb272. Scripts pass _GET_WANTED_INCIDENT_FOR_PED: set while player unwanted in a vehicle (config flag 1034), cleared when wanted; clubdeal sets it after SET_DISPATCH_COPS_FOR_PLAYER."
}
```
