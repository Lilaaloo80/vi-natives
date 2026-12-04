---
ns: OBJECT
aliases: ["_SET_MAP_ENTITY_FLAG"]
confidence: rage.tools iter2-medium
---
## _SET_MODEL_EXTENSION_HASH

```c
// 0xA63E7E095D355162
void _SET_MODEL_EXTENSION_HASH(Any* p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04C17BD0",
 "calls": 24,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(ref, hash, BOOL): resolves the object, gets its extension of type 14aae388c and writes the hash at +8, the field _GET_MODEL_EXTENSION_HASH reads, then rebuilds fragment/physics; scripts set it when the getter differs. Unsorted subblock."
}
```
