---
ns: MISC
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_TRAIT_AT_INDEX

```c
// 0x452DF102B925F743
BOOL _TRY_GET_LOCATION_TRAIT_AT_INDEX(int p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04509FB0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Copies the location's int array (142b31d00 on *0x149e25720), out = arr[index] when 0<=index<count, frees the copy; shared.cs loops i < _GET_NUM_LOCATION_TRAITS(id) (0x62AE) and adds each value. TemplatE<x<Value sort holds."
}
```
