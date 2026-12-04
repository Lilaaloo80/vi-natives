---
ns: OBJECT
aliases: ["_ADD_ASSET_REF_STUB"]
confidence: rage.tools iter2-stub
---
## _ADD_OBJECT_CLEANUP_HANDLE

```c
// 0xE37599FCCF24AC1C
void _ADD_OBJECT_CLEANUP_HANDLE(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A7E3F0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Empty stub: takes the script lock and returns. One gamemodes teardown call beside stub _ADD_ENTITY_CLEANUP_HANDLE (0x8800) on two handles. Placed by order _ADD_ITEM_TO_VEHICLE < x < _ADD_PART_DAMAGE_CALLBACK_TO_VEHICLE."
}
```
