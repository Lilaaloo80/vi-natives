---
ns: MISC
aliases: ["GET_FORMATION_ROTATION", "_GET_GLOBAL_SETTINGS_ENTRY_VECTOR_ARRAY"]
confidence: rage.tools estimate low
---
## _GET_GLOBAL_SETTINGS_INSTANCE_ATTRIBUTE_VECTOR_ARRAY

```c
// 0xD708C40729D70744
Entity _GET_GLOBAL_SETTINGS_INSTANCE_ATTRIBUTE_VECTOR_ARRAY(int p0, int p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044FF400",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "LOW: *0x149e25720+0x180 store, array table +0x128 bsearched by attribute then key (loc<<32|idx), returns {ptr,count,stride 0x10}; script class keyed (loc,i) copies to Vector3[]. Array twin of _TRY_GET_INSTANCE_ATTRIBUTE_VECTOR; prefix kept for rva order"
}
```
