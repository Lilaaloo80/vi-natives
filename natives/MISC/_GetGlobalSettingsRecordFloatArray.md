---
ns: MISC
aliases: ["GET_GANG_HIDEOUT_COORDS"]
confidence: rage.tools estimate low
---
## _GET_GLOBAL_SETTINGS_RECORD_FLOAT_ARRAY

```c
// 0x924D50736A78FDA3
Entity _GET_GLOBAL_SETTINGS_RECORD_FLOAT_ARRAY(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FF4C0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "LOW: store *0x149e25720+0x30, table +0xF8 bsearched by field hash then int id; returns 2-cell {ptr,count} view, stride 4; script copies into a float list. Int-keyed twin of _GET_GLOBAL_SETTINGS_ENTRY_FLOAT_ARRAY; noun kept from that chain."
}
```
