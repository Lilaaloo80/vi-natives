---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _REGISTER_INTERACTION_ON_USE_CHANGED

```c
// 0x738CECCD5D3E098C
void _REGISTER_INTERACTION_ON_USE_CHANGED(int interaction, Any* callback);
```

## Parameters
* **interaction**:
* **callback**:

## Research
```json
{
 "rva": "0x04504F60",
 "calls": 42,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "FUN_1459939b0 appends the delegate to callback list +0x888 of the class-0xD5CBB7E8 interaction (FUN_145993a50, shared with _REGISTER_INTERACTION_END_CALLBACK); 42 calls next to _REGISTER_INTERACTION_ON_TRIGGERED."
}
```
