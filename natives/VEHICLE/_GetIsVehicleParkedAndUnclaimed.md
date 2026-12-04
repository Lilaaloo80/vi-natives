---
ns: VEHICLE
aliases: ["_GET_IS_VEHICLE_IDLE"]
confidence: rage.tools estimate low
---
## _GET_IS_VEHICLE_PARKED_AND_UNCLAIMED

```c
// 0x55884961C95B8932
BOOL _GET_IS_VEHICLE_PARKED_AND_UNCLAIMED(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83A80",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: component 0x30023 flags +0x10: (bit1|bit3) set and bit4 clear, i.e. the 0x3709 test minus bit4; story000 ORs it with 0x4818. Sorts before the plain PARKED twin; 'unclaimed' guessed"
}
```
