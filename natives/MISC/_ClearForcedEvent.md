---
ns: MISC
confidence: rage.tools iter2-medium
---
## _CLEAR_FORCED_EVENT

```c
// 0xD9EAEE483BF333D0
void _CLEAR_FORCED_EVENT(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0445C860",
 "calls": 43,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Removes the hash's entry from map 14ab76ad0 (filled by 0xD66C) and its record map (145ecb9a0), then re-queues the watching map-state requests like 0xD66C. 43 cleanup calls beside _FORCE_RESET_ROBBERY_SITE. Window forces ClearFo..ClearForcedInterior."
}
```
