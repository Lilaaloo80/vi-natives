---
ns: MISC
aliases: ["GET_FORMATION_POSITION_FOR_MEMBER", "_GET_GLOBAL_SETTINGS_ENTRY_HASH_ARRAY"]
confidence: rage.tools estimate low
---
## _GET_GLOBAL_SETTINGS_INSTANCE_ATTRIBUTE_HASH_ARRAY

```c
// 0x85AE99BD03132B2C
Entity _GET_GLOBAL_SETTINGS_INSTANCE_ATTRIBUTE_HASH_ARRAY(int p0, int p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044FF320",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "LOW: *0x149e25720+0x180 store, array table +0xE0 bsearched by attribute then key (loc<<32|idx), returns {ptr,count,stride 4}; script class keyed (loc,i) copies to HashString[]. Array twin of _TRY_GET_INSTANCE_ATTRIBUTE_HASH; prefix kept for rva order"
}
```
