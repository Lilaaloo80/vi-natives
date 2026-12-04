---
ns: MISC
aliases: ["GET_FORMATION_POSITION", "_GET_GLOBAL_SETTINGS_ENTRY_INT_ARRAY"]
confidence: rage.tools estimate low
---
## _GET_GLOBAL_SETTINGS_INSTANCE_ATTRIBUTE_INT_ARRAY

```c
// 0x2C9486A292777E21
Entity _GET_GLOBAL_SETTINGS_INSTANCE_ATTRIBUTE_INT_ARRAY(int p0, int p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044FF390",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "LOW: *0x149e25720+0x180 store, array table +0xC8 bsearched by attribute then key (loc<<32|idx), returns {ptr,count,stride 4}; script class keyed (loc,i) copies to int[]. Array twin of _TRY_GET_INSTANCE_ATTRIBUTE_INT; prefix kept for rva order"
}
```
