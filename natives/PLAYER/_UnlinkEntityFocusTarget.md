---
ns: PLAYER
aliases: ["_UNREGISTER_FOCUS_POINT", "_UNLINK_REGISTRY_ENTRY"]
confidence: rage.tools estimate low
---
## _UNLINK_ENTITY_FOCUS_TARGET

```c
// 0xD5763288B2950DA6
void _UNLINK_ENTITY_FOCUS_TARGET(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0450A370",
 "calls": 39,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: under lock 0x1478b1a40 removes the id from sorted 0x1c-byte registry 0x1478b1a68 that _REGISTER_ENTITY_FOCUS_TARGET fills, refreshing the local player; scripts call it before re-registering. Unl* forced by UnlatchObjectJoint<x<UnlockBlip."
}
```
