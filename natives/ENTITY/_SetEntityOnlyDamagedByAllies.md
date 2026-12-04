---
ns: ENTITY
aliases: ["_SET_ENTITY_ON_MOVING_PLATFORM"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_ONLY_DAMAGED_BY_ALLIES

```c
// 0x2203B2465619270D
void _SET_ENTITY_ONLY_DAMAGED_BY_ALLIES(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C14920",
 "calls": 15,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: dynamic entity +0xec bit 11 set/clear. Set with SET_ENTITY_ONLY_DAMAGED_BY_PLAYER on helis/peds, cleared with INVINCIBLE false/CAN_BE_DAMAGED true: a damage filter. Window NOWEAPONDECALS..ONLY_DAMAGED_BY_PLAYER; noun guessed."
}
```
