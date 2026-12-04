---
ns: MISC
aliases: ["_STAGE_ACTIVITY_GUID_WITH_VALUE"]
confidence: rage.tools estimate low
---
## _SIGNAL_CONTENT_COLLECTION_ITEM_WITH_FLAG

```c
// 0xBAF8F65A463DFB9E
void _SIGNAL_CONTENT_COLLECTION_ITEM_WITH_FLAG(int p0, Entity p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03CD8E90",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: 142b36000: clears the collection's pairs (142b35870), adds (Guid, flag) (142b356e0, as 0xC9C0) then runs the 0x16BD propagation; gamemodes calls it after 0x0F64, checks the same triple with 0x91F7. Verb guessed; sorts before 0x16BD."
}
```
