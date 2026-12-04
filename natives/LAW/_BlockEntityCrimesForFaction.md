---
ns: LAW
aliases: ["_BLOCK_FACTION_FOR_ENTITY"]
confidence: rage.tools iter2-medium
---
## _BLOCK_ENTITY_CRIMES_FOR_FACTION

```c
// 0x8E362010C40045F2
void _BLOCK_ENTITY_CRIMES_FOR_FACTION(Entity p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C05D70",
 "calls": 46,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Adds (1) or removes (0) the faction hash in the entity law component's hash set (142af0ec0, lock 1492c73e8, queued as comp 0x35). Scripts set 1 for law and gangs after _ABSOLVE_PED_CRIMES/_CLEAR_PED_CRIMES_FOR_FACTION, 0 at cleanup."
}
```
