---
ns: OBJECT
confidence: rage.tools exe-ghidra-medium
---
## _SET_OBJECT_EFFECT_PARAM_BOOL

```c
// 0xF96D5A8E41EFEA9D
void _SET_OBJECT_EFFECT_PARAM_BOOL(Entity p0, Hash group, Hash p2, BOOL value);
```

## Parameters
* **p0**:
* **group**:
* **p2**:
* **value**:

## Research
```json
{
 "rva": "0x04C17000",
 "calls": 17,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Entity component 144d9fa40 (same as _GET_OBJECT_EFFECT_PARAM_FLOAT), current render-buffer slot, writes bool into a (group<<32|name) keyed param map; scripts pass group 0x2DEEFADD with name hashes; bool twin of 0x95D8 float/0x76F4 int"
}
```
