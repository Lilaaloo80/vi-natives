---
ns: ENTITY
confidence: rage.tools iter2-medium
---
## _SET_INTERACTION_PRIORITY_FOR_ENTITY

```c
// 0x38C4A028FEB899A0
void _SET_INTERACTION_PRIORITY_FOR_ENTITY(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C154B0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Clamps to -127..127, byte +0xb40 of interaction record (comp 0x22 +0x1e0; queued add when missing). saharadelivery gives three props 100/10/1 right after _SET_ENTITY_INTERACTION_VARIANT_ENABLED. Sorts _SET_HIGHLIGHT_FOR_ENTITY < x < _SET_LIGHTS_*."
}
```
