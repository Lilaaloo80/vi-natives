---
ns: LAW
aliases: ["_GET_PED_CRIMES_OF_TYPE"]
confidence: rage.tools iter2-medium
---
## _GET_PED_CRIMES_FOR_FACTION

```c
// 0x1B177E3B8759EB29
int _GET_PED_CRIMES_FOR_FACTION(Entity p0, Hash p1, Ped p2, Any* p3);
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
 "rva": "0x03C1AF30",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Like 0x6FA1 but looks the faction hash up directly in the entity law record map (141abd610) instead of a type test; returns record id array and count. Getter twin of _CLEAR_PED_CRIMES_FOR_FACTION; sorts after _GET_PED_CRIMES_ENTRY."
}
```
