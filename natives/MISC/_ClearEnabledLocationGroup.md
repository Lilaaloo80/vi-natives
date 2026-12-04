---
ns: MISC
confidence: rage.tools estimate low
---
## _CLEAR_ENABLED_LOCATION_GROUP

```c
// 0x43F6C662AC4B7271
void _CLEAR_ENABLED_LOCATION_GROUP(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CCE170",
 "calls": 36,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: looks the key up in map 0x149e250b0 (key -> location hash list that _TRY_APPLY_LOCATION_STATES fills), queues each listed location for update (140314900) and erases the key. Scripts pass 0xED9B520C once their added flag is set. Order forces ClearE.."
}
```
