---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _REGISTER_INTERACTION_COMPLETION_CALLBACK

```c
// 0x3E19E6E89A725429
void _REGISTER_INTERACTION_COMPLETION_CALLBACK(int interaction, Any* callback);
```

## Parameters
* **interaction**:
* **callback**:

## Research
```json
{
 "rva": "0x04504C50",
 "calls": 19,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Resolves class 0xD5CBB7E8 and FUN_1436cf4a0 appends the delegate to callback list +0x8B0 (cap 16), same pattern as the _REGISTER_INTERACTION_ON_* natives; scripts pass an interaction id and a method."
}
```
