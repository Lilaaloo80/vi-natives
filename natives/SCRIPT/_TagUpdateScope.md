---
ns: SCRIPT
aliases: ["_TAG_SPAWN"]
confidence: rage.tools estimate low
---
## _TAG_UPDATE_SCOPE

```c
// 0xB3B3ABAD40F11A62
void _TAG_UPDATE_SCOPE(Hash p0, Hash p1, Any p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04468850",
 "calls": 332,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (tag, scope, options) -> 142a05900(registry, tag, scope, thread, options, 0, 0); scope arg is the same f_1D8 hash scripts give _TAG_ACTIVATE/_DEACTIVATE_SCOPE; used on tags already spawned (then SET_PED_INTO_VEHICLE). Verb a guess"
}
```
