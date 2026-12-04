---
ns: OBJECT
confidence: rage.tools estimate low
---
## _GET_DOOR_ENTITY_HEALTH

```c
// 0x1A2EA62463046E17
float _GET_DOOR_ENTITY_HEALTH(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD1A40",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 1/1; door -> entity (+0x2c) -> object component, returns the half float at (+0x40)+0xe0, -1.0 when none. gunnut tests < 5.0, criminalfail picks the door with the larger value. Sorts ENTITY_GROUP < x < FROM_ENTITY."
}
```
