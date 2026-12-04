---
ns: WEAPON
confidence: rage.tools estimate low
---
## _SET_ENTITY_WEAPON_STORAGE

```c
// 0xFC28595CA0088AF6
BOOL _SET_ENTITY_WEAPON_STORAGE(Ped p0, Entity p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044C2650",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: ped (type 3) with inventory plus optional target entity and a record array; per matching record removes the weapon item (reason 0x7F13EB4A) and re-adds it with reason 'moved' (0xDFADCFB3); one gamemodes call. Noun guessed"
}
```
