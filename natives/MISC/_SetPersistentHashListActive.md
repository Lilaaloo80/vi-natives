---
ns: MISC
aliases: ["_SET_OBJECT_TYPES_ENABLED", "_ENABLE_HASH_LIST"]
confidence: rage.tools iter1-medium
---
## _SET_PERSISTENT_HASH_LIST_ACTIVE

```c
// 0x3A5FF20611E0852E
void _SET_PERSISTENT_HASH_LIST_ACTIVE(Hash* p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04C17750",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04C17750/0x04C19360: takes 2-cell hash span + category byte (1/2), calls 0x144c192e0(&span,&empty,cat) -> 0x14293f820(DAT_14aae3828,h,cat,1). gamemodes.cs calls on FlowGraph enter w/ property hashes & lists; not SET_PED_DECOMPOSED. Fits SET_OBJECT..SET_PICKUP."
}
```
