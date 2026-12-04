---
ns: PLAYER
aliases: ["_UNREGISTER_INTERACTION_ON_USE_STARTED"]
confidence: rage.tools exe-ghidra-medium
---
## _UNREGISTER_INTERACTION_ON_USE_BEGIN

```c
// 0x9CC6DDA5C7E2C82E
void _UNREGISTER_INTERACTION_ON_USE_BEGIN(int interaction, Any* callback);
```

## Parameters
* **interaction**:
* **callback**:

## Research
```json
{
 "rva": "0x0450A830",
 "calls": 24,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "FUN_145b05920: class 0xD5CBB7E8 manager, removes the matching delegate from list +0x810/+0x814/+0x818 (matcher shared with ON_USE_END); scripts call it between _ON_TRIGGERED and _ON_USE_END."
}
```
