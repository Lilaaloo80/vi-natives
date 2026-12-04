---
ns: LAW
aliases: ["_SET_FACTION_CRIME_FOR_ENTITY"]
confidence: rage.tools iter2-medium
---
## _SET_FACTION_STANDING_FOR_ENTITY

```c
// 0xBB220F6518A9D70E
void _SET_FACTION_STANDING_FOR_ENTITY(Entity p0, Hash p1, Entity p2, Hash p3, BOOL p4, BOOL p5, float p6, BOOL p7);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:

## Research
```json
{
 "rva": "0x03C15210",
 "calls": 37,
 "arg_cells": 10,
 "return_cells": 0,
 "evidence": "Resolves both entities, converts minutes to game time (-1 none) and submits a law record carrying the level hash through the crime-report path (shared with _REPORT_PED_CRIME_WITH_ID). Scripts pass law, player, 0xB846A9F9 (level 2 of 0x1DF6). Setter twin."
}
```
