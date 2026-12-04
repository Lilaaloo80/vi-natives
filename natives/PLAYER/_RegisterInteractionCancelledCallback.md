---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _REGISTER_INTERACTION_CANCELLED_CALLBACK

```c
// 0x8A98AA610C184525
void _REGISTER_INTERACTION_CANCELLED_CALLBACK(int interaction, Any* callback);
```

## Parameters
* **interaction**:
* **callback**:

## Research
```json
{
 "rva": "0x04504BF0",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Resolves the CPlayerAction (class 0xD5CBB7E8) and appends the delegate to its callback list +0x8e0 via the helper _REGISTER_INTERACTION_*_FROM_STRUCT use; called right after _REGISTER_INTERACTION_ON_TRIGGERED."
}
```
