---
ns: ENTITY
confidence: rage.tools estimate low
---
## _SET_ENTITY_GHOSTED

```c
// 0x26DDBE5C164B6E62
void _SET_ENTITY_GHOSTED(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C13AC0",
 "calls": 219,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: any entity +0x34 bit 0x100000 set/clear (same word door-state packing reads). 219 calls on key mission peds, vehicles, props, player ped; swapped old->new entity. GAMEPLAY_CRITICAL also fits; window _SET_ENTITY_FULLY_LOOTED..HAS_GRAVITY."
}
```
