---
ns: MISC
aliases: ["GET_FORMATION_OFFSET", "_GET_GLOBAL_SETTINGS_ENTRY_FLOAT_ARRAY"]
confidence: rage.tools estimate low
---
## _GET_GLOBAL_SETTINGS_INSTANCE_ATTRIBUTE_FLOAT_ARRAY

```c
// 0x2BFC148BF0492F25
Entity _GET_GLOBAL_SETTINGS_INSTANCE_ATTRIBUTE_FLOAT_ARRAY(int p0, int p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044FF240",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "LOW: *0x149e25720+0x180 store, array table +0xF8 bsearched by attribute then key (loc<<32|idx), returns {ptr,count,stride 4}; script class keyed (loc,i) copies to float[]. Array twin of _TRY_GET_INSTANCE_ATTRIBUTE_FLOAT; prefix kept for rva order"
}
```
