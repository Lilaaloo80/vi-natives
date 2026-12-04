---
ns: MISC
aliases: ["TRY_GET_PLAYER_CHARACTER_INFO", "_TRY_GET_GUID_FOR_LOCATION"]
confidence: rage.tools estimate low
---
## _TRY_GET_DATA_FOR_LOCATION

```c
// 0xDEDAFF13C9A5FF1F
BOOL _TRY_GET_DATA_FOR_LOCATION(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04509590",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: map 2 of location table 149e24e78 (only the 7 location natives use it); out = 2 ints (+0x18/+0x1C) and an array of {value, tag hash} (scripts match tag 'time'), so not a GUID. Sorts TriggerScriptedRequest<x<TryGetInstance."
}
```
