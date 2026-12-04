---
ns: ENTITY
confidence: rage.tools estimate low
---
## _SET_ENTITY_INTERACTION_REQUIREMENT

```c
// 0xDCBB5EDFAD546A91
void _SET_ENTITY_INTERACTION_REQUIREMENT(Entity p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C14130",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: slot<4: int +0x8c+slot*4 of interaction comp 0x22, -1 resets; scripts pass (2,0) on a carriable after TASK_CARRIABLE and on a ped. No clear twin; noun a guess between PROMPT and STATE setters."
}
```
