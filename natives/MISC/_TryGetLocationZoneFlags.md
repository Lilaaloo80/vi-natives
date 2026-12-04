---
ns: MISC
aliases: ["_UI_CONTEXT_GET_USE_FLAGS"]
confidence: rage.tools estimate low
---
## _TRY_GET_LOCATION_ZONE_FLAGS

```c
// 0x0272DACEE5EA99AD
BOOL _TRY_GET_LOCATION_ZONE_FLAGS(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x0450A2B0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: map-1 twin of 0x4DE9: bits 0-5 of entry byte +0x19 into *out; gamemodes uses it as 0x4DE9's fallback and tests &16 with _IS_DISCOVERED_CONTENT_LOCATION, &32. ZONE guessed; sorts before _UNLATCH_OBJECT_JOINT."
}
```
