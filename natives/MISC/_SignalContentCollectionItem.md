---
ns: MISC
aliases: ["_STAGE_ACTIVITY_GUID"]
confidence: rage.tools estimate low
---
## _SIGNAL_CONTENT_COLLECTION_ITEM

```c
// 0x16BDCCE79127C2CE
void _SIGNAL_CONTENT_COLLECTION_ITEM(int p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD8EF0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: 142b35930: Guid must be in the definition; marks the runtime record and walks the item's effect lists, adding (item, flag) pairs (142b32e30) and queueing linked Guids. gamemodes: 28DE then this, or when 0x0D22 is false. Verb guessed."
}
```
