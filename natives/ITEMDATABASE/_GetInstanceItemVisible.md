---
ns: ITEMDATABASE
aliases: ["GET_IMPOUND_SLOT_VALID", "_GET_INSTANCE_ITEM_VALID"]
confidence: rage.tools estimate low
---
## _GET_INSTANCE_ITEM_VISIBLE

```c
// 0xD9BCAEDBF52DD574
BOOL _GET_INSTANCE_ITEM_VISIBLE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83600",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: instance pool 14a922ec8 record +0x50 byte (the flag _SET_INSTANCE_ENABLED writes), false when stale; story000 resets a menu entry when false. ENABLED cannot sort after ..._STATUS, word guessed."
}
```
