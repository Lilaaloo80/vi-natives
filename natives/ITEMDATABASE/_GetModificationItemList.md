---
ns: ITEMDATABASE
aliases: ["_GET_MODEL_PART_ITEMS"]
confidence: rage.tools estimate low
---
## _GET_MODIFICATION_ITEM_LIST

```c
// 0x2A34841C4E7BC6BE
Any _GET_MODIFICATION_ITEM_LIST(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A84790",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: key -> item def table 0x14a922f50 (binary search on +0x20, enabled +0x19), returns a {pointer,count} array view of the record's list; shared.cs scans it for a matching key. Sorts _GET_MODEL_PART_SCALE < x < _GET_MODIFICATIONS_OF_WEAPON_ITEM."
}
```
