---
ns: OBJECT
aliases: ["_RESET_OBJECT_PHYSICS_STATE", "_BEGIN_OBJECT_REPOSITION"]
confidence: rage.tools iter2-high
---
## _DEACTIVATE_OBJECT_BUOYANCY

```c
// 0xD648B8B1C7FFB862
void _DEACTIVATE_OBJECT_BUOYANCY(Object p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04C18080",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Exact inverse of _ACTIVATE_OBJECT_BUOYANCY (0x2A16): 1438d7cd0(comp 144e98ba0+0xb0, 0) vs (...,1), and clears +0x307 bit 0x10 that 0x2A16 sets. billionairefun: this, then coords teleport, then _ACTIVATE_OBJECT_BUOYANCY. Region tail unsorted."
}
```
