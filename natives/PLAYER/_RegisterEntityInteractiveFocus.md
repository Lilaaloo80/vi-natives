---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _REGISTER_ENTITY_INTERACTIVE_FOCUS

```c
// 0xB25C555AF7717B77
Hash _REGISTER_ENTITY_INTERACTIVE_FOCUS(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04504A50",
 "calls": 715,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Resolves the entity, builds the focus descriptor (FUN_145224aa0, kind 4) and registers it with FUN_1400b9980, returning the id; 703 calls pass _TAG_GET_PED results and store the id for later release."
}
```
