---
ns: ENTITY
aliases: ["_SET_ENTITY_INTERACTION_OPTION"]
confidence: rage.tools iter2-medium
---
## _SET_ENTITY_INTERACTION_MODE

```c
// 0x47D1C2D7C2382381
void _SET_ENTITY_INTERACTION_MODE(Entity p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C14070",
 "calls": 3,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "slot<4: writes int +0x70+slot*4 of interaction comp 0x22 (queued add if missing, 0 clears) - the field _CLEAR_ENTITY_INTERACTION_SLOT_MODE zeroes, so its setter twin; scripts pass (2,1)/(0,1) on carriables; sorts LOCKON_MODE..PROMPT."
}
```
