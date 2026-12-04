---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _REGISTER_GENERIC_INTERACTIVE_FOCUS

```c
// 0x2C9D74213EE6EBC6
Hash _REGISTER_GENERIC_INTERACTIVE_FOCUS(Any data);
```

## Parameters
* **data**:

## Return value

## Research
```json
{
 "rva": "0x04504AD0",
 "calls": 929,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "FUN_141be4e80 builds the same focus descriptor from a struct holding an entity or coords plus preset hash and flags, registers it with FUN_1400b9980 (as 0xB25C does) and returns the id; 929 call sites."
}
```
