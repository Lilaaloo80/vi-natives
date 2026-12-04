---
ns: SCRIPT
aliases: ["_UPDATE_COLLECTION_ITEM", "_UNREGISTER_TRACKED_SET_ITEM"]
confidence: rage.tools estimate low
---
## _UNREGISTER_TRACKED_SUBSCRIPTION

```c
// 0x3CEB6BF68C309CC0
void _UNREGISTER_TRACKED_SUBSCRIPTION(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0450AAA0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: 1415a8340 finds the client in map 147bc4e40/48 and removes the key; same shared class calls it when its handler dictionary drops a key and per key on dispose. Twin of 0xEE97; sorts after _UNREGISTER_TRACKED_OBJECT"
}
```
