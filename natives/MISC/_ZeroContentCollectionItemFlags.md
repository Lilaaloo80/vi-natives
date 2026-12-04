---
ns: MISC
aliases: ["_ZERO_ACTIVITY_GUIDS"]
confidence: rage.tools estimate low
---
## _ZERO_CONTENT_COLLECTION_ITEM_FLAGS

```c
// 0x28DE783E70651B27
void _ZERO_CONTENT_COLLECTION_ITEM_FLAGS(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CDA0D0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 143cdaf60 finds the runtime record in 0x1492dff90, sets its dirty byte and empties its (item, flag) pair map; gamemodes calls it right before 0x16BD and reads 0x8F26 after. Tail of the WORLD_STATE subblock forces a late verb."
}
```
