---
ns: MISC
aliases: ["_UNLOCK_LOCATION_STATES", "_UNAPPLY_LOCATION_STATES"]
confidence: rage.tools estimate low
---
## _UNAPPLY_LOCATION_GROUP

```c
// 0x9DBD999782D7B7F1
int _UNAPPLY_LOCATION_GROUP(Hash p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03CD9950",
 "calls": 19,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: twin of _TRY_APPLY_LOCATION_GROUP: removes the span's location hashes from the group key's list in map 0x149e250b0 (142f69970), refreshing each; returns 0. Shares the GROUP noun; TryGet<Unapply<Undo holds."
}
```
