---
ns: ENTITY
confidence: rage.tools estimate low
---
## _SET_CONSTANT_FLAG_FOR_ENTITY

```c
// 0xFA503D9259C7B876
void _SET_CONSTANT_FLAG_FOR_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C12B60",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: leaf; dynamic entity byte +0xEA |= 2, never cleared. One call on a vehicle after SET_VEHICLE_STRONG and DECOR_SET_BOOL, before SET_ENTITY_INVINCIBLE. Bit meaning unread; window _SET_CHARACTER_LEVEL_OF_COMPOUND.._SET_CURRENT_STATE."
}
```
