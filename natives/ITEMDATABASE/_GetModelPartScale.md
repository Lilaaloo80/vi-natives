---
ns: ITEMDATABASE
aliases: ["GET_PART_CONDITION"]
confidence: rage.tools estimate low
---
## _GET_MODEL_PART_SCALE

```c
// 0x464CBA94B8F82BF2
float _GET_MODEL_PART_SCALE(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A84730",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: same 0x70-stride table 14763b978 as _GET_MODEL_PART_OFFSET, returns the float at entry +0x60 (0 if absent); only a native.cs wrapper calls it. Sorts between _GET_MODEL_PART_OFFSET and _GET_MODIFICATION_ITEM_LIST."
}
```
