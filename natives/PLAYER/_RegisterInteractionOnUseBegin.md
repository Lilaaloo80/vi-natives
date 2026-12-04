---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _REGISTER_INTERACTION_ON_USE_BEGIN

```c
// 0x9F9B421BBF06A4A4
void _REGISTER_INTERACTION_ON_USE_BEGIN(int interaction, Any* callback);
```

## Parameters
* **interaction**:
* **callback**:

## Research
```json
{
 "rva": "0x04504F00",
 "calls": 13,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "FUN_144513d60 appends the delegate to callback list +0x810 of the class-0xD5CBB7E8 interaction (FUN_1436cf120); scripts call it between _REGISTER_INTERACTION_ON_TRIGGERED and _REGISTER_INTERACTION_ON_USE_ENDED."
}
```
