---
ns: MISC
aliases: ["GET_GANG_SPAWN_COORDS"]
confidence: rage.tools estimate low
---
## _GET_GLOBAL_SETTINGS_RECORD_GUID_ARRAY

```c
// 0x7EE9354ECFC00A3E
Entity _GET_GLOBAL_SETTINGS_RECORD_GUID_ARRAY(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FF530",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "LOW: store *0x149e25720+0x30, table +0x140 bsearched by field hash then int id; returns 2-cell {ptr,count} view, stride 0x10; script copies into a System.Guid list. Int-keyed twin of _GET_GLOBAL_SETTINGS_ENTRY_GUID_ARRAY; noun kept from that chain."
}
```
