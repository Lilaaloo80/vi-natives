---
ns: LAW
aliases: ["_GET_FACTION_STANDING_OF_ENTITY"]
confidence: rage.tools iter2-medium
---
## _GET_FACTION_STANDING_FOR_ENTITY

```c
// 0x1DF6322485C715F2
Hash _GET_FACTION_STANDING_FOR_ENTITY(Entity p0, Hash p1, Entity p2, BOOL p3);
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
 "rva": "0x03C0ACB0",
 "calls": 10,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Looks up the entity's law record for faction/target (142aeefa0, optional position) and returns record+0xd0, a 6-step level hash (0,DCE6E966..9326A70C; scripts map to 0-6). 0xBB22 sets the same level (passes B846A9F9). Getter twin."
}
```
