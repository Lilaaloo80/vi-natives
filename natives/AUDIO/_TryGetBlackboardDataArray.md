---
ns: AUDIO
aliases: ["TRY_GET_INVENTORY_ITEM_COUNT", "_TRY_GET_PERSCHAR_DATA_ARRAY"]
confidence: rage.tools r1-medium
---
## _TRY_GET_BLACKBOARD_DATA_ARRAY

```c
// 0xBC924BC5DB36A6E2
Any _TRY_GET_BLACKBOARD_DATA_ARRAY(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BFA3D0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "142f738f0 finds (group,key) in map 147efe980 and builds a script array from the stored typed values: getter twin of F03D _ADD_BLACKBOARD_DATA_ARRAY (scripts use group 0x571BDCE9). Noun matched to setters; BOOL<x<HASH holds."
}
```
