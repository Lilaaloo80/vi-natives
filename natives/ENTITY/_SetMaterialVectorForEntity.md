---
ns: ENTITY
confidence: rage.tools exe-ghidra-medium
---
## _SET_MATERIAL_VECTOR_FOR_ENTITY

```c
// 0x81DAE8386FD92B07
void _SET_MATERIAL_VECTOR_FOR_ENTITY(Entity p0, int index, Hash variable, Vector3 value);
```

## Parameters
* **p0**:
* **index**:
* **variable**:
* **value**:

## Research
```json
{
 "rva": "0x03C15940",
 "calls": 8,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "drawable component (144d9fa40, as _SET_MATERIAL_FILL_LEVEL_FOR_ENTITY) slot by index -> shader group +0xa0 -> 144fe4690(group, hash, vector) sets a shader variable; clublaunchparty sets several hashed vectors on slot 0"
}
```
