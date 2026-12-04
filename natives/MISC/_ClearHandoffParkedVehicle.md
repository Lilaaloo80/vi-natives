---
ns: MISC
aliases: ["_CLEAR_HANDOFF_POI_ENTITY"]
confidence: rage.tools estimate low
---
## _CLEAR_HANDOFF_PARKED_VEHICLE

```c
// 0x96C24F740576EE02
BOOL _CLEAR_HANDOFF_PARKED_VEHICLE(int p0, Entity p1, BOOL p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x0445CD60",
 "calls": 7,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: estate id (0 = every owned estate of the local player) + entity: non-vehicle sets out=1; else stored-vehicle id and vehicle class (142b227f0) feed the estate lot lookup 142b21d30 shared with 89DB. Bound ClearHalt*..ClearHd; noun guessed"
}
```
