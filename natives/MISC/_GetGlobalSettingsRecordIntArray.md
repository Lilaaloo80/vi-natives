---
ns: MISC
aliases: ["GET_GANG_TERRITORY_EXTENTS"]
confidence: rage.tools estimate low
---
## _GET_GLOBAL_SETTINGS_RECORD_INT_ARRAY

```c
// 0x0CA73D1CBCB7EB67
Entity _GET_GLOBAL_SETTINGS_RECORD_INT_ARRAY(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FF610",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "LOW: store *0x149e25720+0x30, table +0xC8 bsearched by field hash then int id; returns 2-cell {ptr,count} view, stride 4; script copies into a int list. Int-keyed twin of _GET_GLOBAL_SETTINGS_ENTRY_INT_ARRAY; noun kept from that chain."
}
```
