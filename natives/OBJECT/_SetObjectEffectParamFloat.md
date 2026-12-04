---
ns: OBJECT
aliases: ["_SET_OBJECT_ANIM_FLOAT"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_OBJECT_EFFECT_PARAM_FLOAT

```c
// 0x95D8CC32BFAFCE0B
void _SET_OBJECT_EFFECT_PARAM_FLOAT(Entity p0, Hash group, Hash p2, float value);
```

## Parameters
* **p0**:
* **group**:
* **p2**:
* **value**:

## Research
```json
{
 "rva": "0x04C17070",
 "calls": 115,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Same keyed param map as _GET_OBJECT_EFFECT_PARAM_FLOAT (component 144d9fa40, render-buffer slot, key group<<32|name) written with a float via 144f82240; 115 calls with group 0x2DEEFADD and values 0..1; sits between the bool and int setters"
}
```
