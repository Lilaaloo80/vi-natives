---
ns: OBJECT
aliases: ["REQUEST_STREAMED_TEXTURE_DICT", "_REQUEST_PROPS_DETACH"]
confidence: rage.tools iter2-medium
---
## _REQUEST_PROPS_VISIBILITY

```c
// 0x7564A64B94C1FF5E
void _REQUEST_PROPS_VISIBILITY(Any* p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C11A90",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Array of objects: via each attach parent the same +0x53|0x40 task flag or 141bd34a0(comp, BOOL); scripts pass one-entity arrays with 0 after _SET_ENTITY_CARRYING_FLAG(e,8,1); undone by 0x7B82 _RESET_CARRIABLE_PROPS_VISIBILITY"
}
```
