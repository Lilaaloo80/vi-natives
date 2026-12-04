---
ns: ENTITY
aliases: ["_SET_ENTITY_LIGHTS_OFF"]
confidence: rage.tools iter1-medium
---
## _SET_ENTITY_OBJECT_INTERACTION_FLAG

```c
// 0x738FA490DB1C35C1
void _SET_ENTITY_OBJECT_INTERACTION_FLAG(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C3000",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x044C3000->0x044eeb20: CObject only (+0x30==4), gets/creates interaction/carriable comp 0x22 (FUN_140a0aa60) and toggles bit 20 (0x100000) of +0x180 firing callback (+0x1a0,0x14); called beside _SET_ENTITY_INTERACTION_FLAGS; NOT entity lights."
}
```
