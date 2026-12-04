---
ns: ENTITY
aliases: ["_SET_ENTITY_INVISIBLE_TO_TEAM"]
confidence: rage.tools iter2-stub
---
## _SET_ENTITY_GHOSTED_FOR_TEAM

```c
// 0x26EA3D1B72750F90
void _SET_ENTITY_GHOSTED_FOR_TEAM(Entity p0, int p1, int p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04C16C20",
 "calls": 3,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Stub: empty handler body. shops passes seated non-player peds or a networked vehicle after NETWORK_REQUEST_CONTROL with an int and two flags; name kept from prior reading, unprovable."
}
```
