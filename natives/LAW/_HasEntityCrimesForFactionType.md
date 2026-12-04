---
ns: LAW
aliases: ["_HAS_ENTITY_TRIGGERED_EVENT_AGAINST_ENTITY", "_HAS_PED_COMMITTED_CRIME_OF_CATEGORY"]
confidence: rage.tools iter2-medium
---
## _HAS_ENTITY_CRIMES_FOR_FACTION_TYPE

```c
// 0x15FA506FF1BA23FF
BOOL _HAS_ENTITY_CRIMES_FOR_FACTION_TYPE(Entity p0, int p1, Ped p2, BOOL p3);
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
 "rva": "0x03C1B020",
 "calls": 187,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Entity law component +0x9c: 1451ac800 tests its records for a faction type, optional offender ped, and the entity position when b3. Scripts pass types 0/4 (PLAYER,0,PLAYER,1). Type twin of _HAS_ENTITY_CRIMES_FOR_FACTION."
}
```
