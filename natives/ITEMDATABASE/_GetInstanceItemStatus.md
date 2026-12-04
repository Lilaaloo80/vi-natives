---
ns: ITEMDATABASE
aliases: ["GET_IMPOUND_SLOT_STATE", "_GET_INSTANCE_ITEM_STATE"]
confidence: rage.tools estimate low
---
## _GET_INSTANCE_ITEM_STATUS

```c
// 0xC61CC6A37AB3C49F
int _GET_INSTANCE_ITEM_STATUS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A835C0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: instance pool 14a922ec8 record +0x40 int, 0 when stale; gamemodes tests it against 6 and 7. Not the +0 field _SET_INSTANCE_STATE writes, so STATUS not STATE. Sorts between ..._HASH and +0x50 getter."
}
```
