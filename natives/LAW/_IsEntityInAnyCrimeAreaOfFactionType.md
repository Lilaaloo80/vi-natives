---
ns: LAW
aliases: ["_IS_ENTITY_IN_ANY_ZONE_OF_TYPE", "_IS_ENTITY_IN_ANY_CRIME_AREA_OF_TYPE"]
confidence: rage.tools iter2-medium
---
## _IS_ENTITY_IN_ANY_CRIME_AREA_OF_FACTION_TYPE

```c
// 0xDF2317713B018019
BOOL _IS_ENTITY_IN_ANY_CRIME_AREA_OF_FACTION_TYPE(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C1B0A0",
 "calls": 21,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Entity law record map + entity position (+0x70) -> 140b1ff50 tests whether any record area of a faction of that type contains it. Scripts pass (PLAYER_PED_ID,0) in wanted checks. Type twin of 0x5AF5."
}
```
