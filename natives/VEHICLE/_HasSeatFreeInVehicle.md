---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _HAS_SEAT_FREE_IN_VEHICLE

```c
// 0x65EB595747E04F8D
BOOL _HAS_SEAT_FREE_IN_VEHICLE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A882A0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: loops layout seats (144eb3780); true if a seat has seat-info +0x30 bit15 and, unless the bool, not +0x34 bit7. No occupant test seen, so 'free' may mean usable. Armoured truck falls back to entry point 7/8 when false."
}
```
