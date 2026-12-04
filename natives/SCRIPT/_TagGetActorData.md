---
ns: SCRIPT
aliases: ["_TAG_GET_ACTIVITY_POINT_DATA"]
confidence: rage.tools estimate low
---
## _TAG_GET_ACTOR_DATA

```c
// 0xEEDDBDF1A91D70A6
BOOL _TAG_GET_ACTOR_DATA(Hash p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044663D0",
 "calls": 66,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: (tag,scope,&out) looks the tag up in typed table +0xf0 (same lookup 142a042d0 as _TAG_GET_OR_ADD_PERSCHAR), copies its 48-byte transform record, returns found. Its tags are PersChar tags (_TAG_GET_PERSCHAR_PED). Window forbids PERSCHAR; ACTOR is a guess."
}
```
