---
ns: LAW
aliases: ["_GET_PED_CRIMES_NEAR_PED", "_GET_PED_CRIMES_BY_CATEGORY"]
confidence: rage.tools iter2-medium
---
## _GET_PED_CRIMES_AT_POSITION_BY_FACTION_TYPE

```c
// 0x5637C66490F80792
int _GET_PED_CRIMES_AT_POSITION_BY_FACTION_TYPE(Entity p0, int p1, Ped p2, Any* p3);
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
 "rva": "0x03C1ACD0",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Entity law record map (lock 1492c73e8): keeps records whose faction is of the type (same test as _IS_FACTION_OF_TYPE) and whose area contains the entity position, optional offender filter; fills id array, returns count."
}
```
