---
ns: LAW
aliases: ["_GET_PED_CRIMES_AGAINST_ENTITY", "_GET_PED_CRIMES_BY_WITNESS"]
confidence: rage.tools iter2-medium
---
## _GET_PED_CRIMES_BY_FACTION_TYPE

```c
// 0x6FA1A1E83DD2C8BE
int _GET_PED_CRIMES_BY_FACTION_TYPE(Entity p0, int p1, Ped p2, Any* p3);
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
 "rva": "0x03C1AE40",
 "calls": 4,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Same walk as 0x5637 without the position test: all law records of factions of the given type, optional offender filter, ids into a script array, count back; shared.cs passes (PLAYER,0,PLAYER,&ids) then reads _GET_PED_CRIMES_ENTRY."
}
```
