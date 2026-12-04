---
ns: SCRIPT
aliases: ["_CLEAR_FORCED_EVENT_RECORD"]
confidence: rage.tools estimate low
---
## _CLEAR_FORCED_EVENT_SITE_STATE

```c
// 0x060375BA5678B755
void _CLEAR_FORCED_EVENT_SITE_STATE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0445C810",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: erases the site hash from map 14ab76ba8, the same erase _SET_ROBBERY_SITE_STATE(site,0) does. robberbankjob calls 0xD9EA(id), _SET_ROBBERY_FLAGS, then this per site. Must sort between 0x6768 and 0xD9EA (ClearForcedEvent*)."
}
```
