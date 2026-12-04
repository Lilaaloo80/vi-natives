---
ns: OBJECT
aliases: ["_IS_GROUP_OF_ENTITY_BROKEN"]
confidence: rage.tools estimate low
---
## _IS_GROUP_JOINT_BROKEN

```c
// 0x6289CDECA0F87635
BOOL _IS_GROUP_JOINT_BROKEN(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04502C70",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: 3/1; resolves entity, validates the bone via the _LATCH_OBJECT_JOINT helper and reads the fragment group joint record (144e25680); shared.cs skips _SNAP_OBJECT_JOINT_TO_RATIO when true. Sorts x < _IS_GROUP_JOINT_LATCHED."
}
```
