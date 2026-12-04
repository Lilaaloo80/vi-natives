---
ns: MISC
aliases: ["GET_GANG_TERRITORY_SIZE"]
confidence: rage.tools estimate low
---
## _GET_GLOBAL_SETTINGS_RECORD_VECTOR_ARRAY

```c
// 0x094D350D658FC9FF
Entity _GET_GLOBAL_SETTINGS_RECORD_VECTOR_ARRAY(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FF680",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "LOW: store *0x149e25720+0x30, table +0x128 bsearched by field hash then int id; returns 2-cell {ptr,count} view, stride 0x10; script copies into a Vector3 list. Int-keyed twin of _GET_GLOBAL_SETTINGS_ENTRY_VECTOR_ARRAY; noun kept from that chain."
}
```
