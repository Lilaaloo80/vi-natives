---
ns: VEHICLE
aliases: ["_HAS_ENTITY_IN_SCRIPT_LIST"]
confidence: rage.tools estimate low
---
## _HAS_ATTACHED_OBJECTS_LATCHED

```c
// 0x2406FA358778EF86
BOOL _HAS_ATTACHED_OBJECTS_LATCHED(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A88000",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: walks the vehicle's entity list (140897ee0 +0x948, 12-byte guids); true if an entry of type 4 (object) has physics comp byte +0x308 bit1 set. monkeylab gates a prop check on it. Noun 'latched' guessed; sorts HasAllCarriages..HasInstantFill."
}
```
