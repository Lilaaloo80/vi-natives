---
ns: MISC
aliases: ["_GET_ESTATE_AREAS"]
confidence: rage.tools estimate low
---
## _GET_ESTATE_ENTRY_ENTITIES

```c
// 0x6220A49297974C21
Any _GET_ESTATE_ENTRY_ENTITIES(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445DE40",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: group table 147bd7ad0 (142b399c0) -> 2-cell array view {ptr,count,stride 4} of member hashes; story000 passes each _GET_REAL_ESTATE_ENTRIES entry f_4 and feeds members to E3FF; sorts after E3FF, before _GET_ESTATE_ENTRY_GUID"
}
```
