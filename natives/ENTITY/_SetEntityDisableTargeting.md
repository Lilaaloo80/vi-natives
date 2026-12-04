---
ns: ENTITY
aliases: ["SET_ENTITY_CUSTOM_PICKUP_RADIUS"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_DISABLE_TARGETING

```c
// 0x194761E6759EF93A
void _SET_ENTITY_DISABLE_TARGETING(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C13880",
 "calls": 17,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: demoted SET_ENTITY_CUSTOM_PICKUP_RADIUS: arg is BOOL (scripts pass 1/0), not a radius; sets flag 30 of targeting comp 0x3B (created on 1). On parked, undriveable vehicles. Sorts DisableFire<X<Dynamic."
}
```
