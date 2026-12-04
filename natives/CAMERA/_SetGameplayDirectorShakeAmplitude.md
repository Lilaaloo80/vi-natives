---
ns: CAMERA
aliases: ["_SET_GAMEPLAY_CAM_SHAKE_NAMED_AMPLITUDE"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_GAMEPLAY_DIRECTOR_SHAKE_AMPLITUDE

```c
// 0x7020758A01022391
void _SET_GAMEPLAY_DIRECTOR_SHAKE_AMPLITUDE(int shakeHash, float amplitude);
```

## Parameters
* **shakeHash**:
* **amplitude**:

## Research
```json
{
 "rva": "0x03CD7550",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "finds the named shake in the gameplay director's shake map (+0x244/+0x248, else list +0x230), stores the amplitude at +0x38 and stops it when negative; shares code with SET_GAMEPLAY_CAM_SHAKE_AMPLITUDE; scripts pass a shake hash and 0 before SHAKE_GAMEPLAY_CAM."
}
```
