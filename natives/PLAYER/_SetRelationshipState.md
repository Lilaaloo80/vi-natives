---
ns: PLAYER
aliases: ["_SET_PROTAGONIST_MODE", "_SET_PROTAGONIST_RELATIONSHIP_CURRENT_LEVEL"]
confidence: rage.tools r1-high
---
## _SET_RELATIONSHIP_STATE

```c
// 0x3F29BC097139E9E0
void _SET_RELATIONSHIP_STATE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04508860",
 "calls": 20,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Unless locked (+0x190/+0x191) writes manager +0x194, the field _GET_RELATIONSHIP_STATE returns and _GET_RELATIONSHIP_TIER buckets; clears +0x180. Was PROTAGONIST_RELATIONSHIP_*, which sorts before the SetRectLight* run above it; SetRelationship* fits."
}
```
