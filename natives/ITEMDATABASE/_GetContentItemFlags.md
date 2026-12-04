---
ns: ITEMDATABASE
confidence: rage.tools iter2-medium
---
## _GET_CONTENT_ITEM_FLAGS

```c
// 0xC2FB115B1654CE7E
int _GET_CONTENT_ITEM_FLAGS(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A82540",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Lock-free: guid -> 64-bit key, lookup in content map 14a922c08 (as _IS_VALID_GUID), returns entry u32 +0x24; gamemodes tests bits 0x100/0x8000/0x10000 after _IS_VALID_GUID beside _GET_INSTANCE_* peers. Window GET_CLOSEST_VEHICLE<X<GET_CONVERTIBLE_ROOF_STATE"
}
```
