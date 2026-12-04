---
ns: PHYSICS
confidence: rage.tools exe-ghidra-medium
---
## _ROPE_BREAK

```c
// 0x22EEEF23623D1351
Entity _ROPE_BREAK(Entity rope, Any* pointSpec);
```

## Parameters
* **rope**:
* **pointSpec**:

## Return value

## Research
```json
{
 "rva": "0x04461520",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "Resolves the rope with the rope resolver (14447f6b0 shared by _ROPE_*), converts a point spec (vertex/distance types) and 140802d80 creates a new rope from it, returning its handle; scripts pass a distance spec then delete the result"
}
```
