---
ns: PHYSICS
confidence: rage.tools iter2-medium
---
## _REMOVE_CONSTRAINT

```c
// 0x35CE4BC91654C7BA
void _REMOVE_CONSTRAINT(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C10BB0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Handle (gen<<16|index, >=0x10000) into physics +0x20ba0 pool that _CONSTRAIN_ENTITY_TO_ENTITY fills; generation-checked delete under lock; scripts call it releasing held boat/heli; sorts RemoveChildGoal..RemoveDecal"
}
```
