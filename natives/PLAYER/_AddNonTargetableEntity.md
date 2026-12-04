---
ns: PLAYER
aliases: ["_ADD_IGNORED_TARGET_ENTITY"]
confidence: rage.tools iter1-medium
---
## _ADD_NON_TARGETABLE_ENTITY

```c
// 0x664F7B66A047DC8C
void _ADD_NON_TARGETABLE_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C04A10",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C04A10(impl 0x03c38850) adds entity pool ID to targeting-ignore list 0x14a49c298; paired with 0x03C11220 in airportheistdrone.cs. 0x03C049B0 ADD_PETROL_TRAIL_DECAL_INFO (impl 0x03c37c30) is C++ bump; true win ADD_EXPLOSION..ADD_OWNED_EXPLOSION & REMOVE_MODEL_SWAP.."
}
```
