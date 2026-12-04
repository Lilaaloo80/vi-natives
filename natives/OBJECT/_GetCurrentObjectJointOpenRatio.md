---
ns: OBJECT
aliases: ["_GET_COMPONENT_HEALTH"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_CURRENT_OBJECT_JOINT_OPEN_RATIO

```c
// 0x2E1C42EE7BB4BCA2
float _GET_CURRENT_OBJECT_JOINT_OPEN_RATIO(Entity p0, int boneIndex);
```

## Parameters
* **p0**:
* **boneIndex**:

## Return value

## Research
```json
{
 "rva": "0x044FEF60",
 "calls": 13,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "validates the bone joint like _LATCH_OBJECT_JOINT (SharedBy38) and FUN_144e25680, returns a joint value; scripts call it after _UNLATCH_OBJECT_JOINT and test safe_door > 0.95 or == 0.0, a normalised open ratio"
}
```
