---
ns: VEHICLE
aliases: ["_ARE_ALL_PLANE_AILERONS_INTACT", "_ARE_ALL_VEHICLE_BUMPERS_INTACT"]
confidence: rage.tools r1-high
---
## _ARE_ALL_AILERONS_BROKEN

```c
// 0xF775565A7369F548
BOOL _ARE_ALL_AILERONS_BROKEN(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A7E9B0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Plane only (+0xfa==1): true when every part of model group +0x10 is detached (140a57bc0, fragment group == -1), the group _IS_ANY_AILERON_BROKEN tests with ANY. Planes have no bumpers and the predicate is broken, not intact."
}
```
