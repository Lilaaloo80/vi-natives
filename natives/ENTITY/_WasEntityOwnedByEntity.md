---
ns: ENTITY
aliases: ["_WAS_ENTITY_LINKED_TO_ENTITY", "_WAS_ENTITY_REGISTERED_WITH_ENTITY"]
confidence: rage.tools iter2-medium
---
## _WAS_ENTITY_OWNED_BY_ENTITY

```c
// 0xD02B687D871EB9E6
BOOL _WAS_ENTITY_OWNED_BY_ENTITY(Entity p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C184E0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Entity A's ownership component (helper of _SET_ENTITY_OWNER/_GET_ENTITY_MOST_RECENT_OWNER_DATA) scanned: 0x30-byte owner entries (count +0x14) for B's handle. Script returns early when a ped owned it. Window USE_PARTICLE_FX_ASSET..WASH_DECALS_FROM_VEHICLE."
}
```
