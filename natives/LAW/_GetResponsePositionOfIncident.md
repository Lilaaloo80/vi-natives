---
ns: LAW
confidence: rage.tools estimate low
---
## _GET_RESPONSE_POSITION_OF_INCIDENT

```c
// 0xB64F9880642AC1D1
BOOL _GET_RESPONSE_POSITION_OF_INCIDENT(int p0, Any* p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E87680",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: incident by id, skipped when vfunc +0x88 unless arg3; finds the type-7 participant's response object (1411c6700) and writes its +0x7f0 position to the Vector3 out. Truck heist gates on it; breaks order vs inferred _GET_ROLE_ITEMS_IN_INVENTORY."
}
```
